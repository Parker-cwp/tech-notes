---
title: "ego(lite)：给 AI Agent 一套真实浏览器环境"
description: "从 Chromium、Task Space、Profile、Snapshot 和 ego-browser Harness 理解 ego(lite)，并整理 Codex 前端设计参考、Web 测试、数据采集与重复业务流程自动化的实践方式。"
pubDate: 2026-12-16
updatedDate: 2026-12-16
tags: ["Agent", "浏览器自动化", "Codex", "Playwright", "Skill", "前端"]
toc: "side"
mermaid: true
---

让 Codex 写前端并不难，难的是让它知道页面实际上长什么样、按钮点完之后发生了什么，以及登录后的业务系统里到底有哪些页面。只给模型一张截图，它看不到 DOM，也无法验证交互；让它临时启动一个全新的浏览器，又常常需要重新登录。

[ego(lite)](https://www.egolite.ai/) 提供了另一种思路：让 AI Agent 直接操作本机的真实浏览器，在独立的任务工作区中完成网页观察、操作和验证。

它不是一个 AI 建站工具，也不是新的大语言模型。**它解决的是 Agent 如何使用浏览器的问题。**

> [!NOTE]
> 本文依据 2026 年 12 月 16 日查阅的官方文档与公开仓库，命令以仓库中 2026-11-29 更新的 ego-browser 使用指南（2.3.1）为参考。产品持续迭代，实际使用时应以本机 `ego-browser skill` 输出为准。下文的业务流程是工程实践建议，不代表已经在相应业务网站上实测通过。

## 1. ego(lite) 是什么

ego(lite) 是基于 Chromium 构建、面向人和 Agent 协作的桌面浏览器。它支持 Codex、Claude Code，以及其他能够在本机执行命令的 Agent。Agent 不需要成为浏览器扩展，也不必仅靠屏幕坐标操作页面，而是通过 `ego-browser` 接口访问浏览器。

| 项目 | 说明 |
| --- | --- |
| 浏览器 | 基于 Chromium 的桌面应用 |
| 系统 | macOS、Windows；Linux 根据官方 README 仍在规划中 |
| Agent 接入 | `ego-browser` Skill + CLI |
| 自动化方式 | JavaScript API、语义快照、DOM 查询、CDP、鼠标键盘 |
| 会话 | 可通过浏览器 Profile 使用登录状态，支持人机接管 |
| 开源范围 | Agent Skill 和自动化 Harness 开源；浏览器应用本体闭源 |
| 官网 | [egolite.ai](https://www.egolite.ai/) |
| 仓库 | [citrolabs/ego-lite](https://github.com/citrolabs/ego-lite) |

普通的网页搜索工具擅长检索公开资料，Agent 浏览器则更适合处理需要登录、交互或观察动态页面的任务。两者不是替代关系。

## 2. 架构：Agent、Harness 和浏览器

ego(lite) 采用本地浏览器与 JavaScript 自动化运行时分离的架构。对调用方而言，AI Agent 负责拆解任务和生成脚本，浏览器负责执行真实页面操作。

```mermaid
flowchart TD
    U[用户任务] --> A[Codex / Claude Code / 自定义 Agent]
    A --> S[ego-browser Skill]
    S --> C[ego-browser CLI]
    C --> B[Chromium Browser Process]
    B --> N[Node Service / JavaScript Runtime]
    N --> E[EgoBindings / CDP]
    E --> B
    B --> T[Task Space / Tabs]
    P[Browser Profile] --> T
    T --> W[真实 Web 页面]
    B -->|执行结果| C
    C -->|快照和结果| A
```

这里有几个值得区分的层次：

- **Skill**：声明 Agent 如何选取页面、执行操作、等待结果和处理异常。入口 Skill 会引导 Agent 读取本机版本匹配的使用指南。
- **CLI**：接收 JavaScript 脚本，通过连接把请求提交给运行中的浏览器。
- **Browser Process**：持有真实页面、标签页、任务工作区和 Profile，并协调浏览器操作。
- **Node Service / Runtime**：执行脚本、提供 JavaScript 运行环境。它不直接拥有标签页。
- **EgoBindings**：通过原生 JavaScript 绑定连接上层 SDK 与浏览器，提供语义快照、任务控制及 CDP 等能力。

公开仓库并不包含完整的 Chromium 浏览器实现。因此，单独 clone 源码或者安装 Skill，并不意味着已经拥有可以运行真实浏览器任务的环境。

相关架构以[官方 CLI Architecture](https://github.com/citrolabs/ego-lite/wiki/Ego-Browser-CLI-Architecture) 和仓库 [AGENTS.md](https://github.com/citrolabs/ego-lite/blob/main/AGENTS.md) 为准。

## 3. 核心机制

### 3.1 Task Space：按任务组织浏览器

一个 Task Space 持有一个任务使用的标签页。比如研究一个网站、检查一个订单导出流程，都可以拥有自己的 Space。

Agent 可以在工作区内连续执行多轮脚本；用户也可以查看任务进度，并在需要验证码、登录或授权时接管浏览器，完成操作后再交还控制权。

但 Space 和 Profile 不能混为一谈。不同 Space 可以使用同一 Profile。如果要隔离多个账号，应该为它们选择不同的 Profile，而不是认为开多个 Space 就天然隔离了 Cookie。

### 3.2 Profile：复用浏览器身份

Profile 管理 Cookie、站点存储和会话状态。安装时可以选择导入已有浏览器的数据，也可以单独准备一个工作 Profile。

它最大的价值是减少每次自动化都重新走登录流程的成本。但会话仍可能过期，网站也可能要求重新验证。对电商后台、财务、企业系统等场景，更推荐使用专门的工作 Profile 和最小权限账号，而不是将个人浏览器数据全部交给 Agent。

### 3.3 Snapshot：让 Agent 理解页面

Snapshot 将网页中的可交互结构转换成相对紧凑的文本表示。模型不必每次都读整份 HTML，也不必从截图猜按钮坐标。

官方介绍的原生快照机制可以观察 iframe、Shadow DOM 等复杂页面结构，减少单纯脚本注入或静态网页抓取的局限；但 Canvas 绘制的图表、复杂编辑器等仍可能需要截图辅助。

一次典型操作是：

```mermaid
flowchart TD
    O[打开页面] --> S[读取 Snapshot]
    S --> A[根据当前元素引用执行操作]
    A --> W[等待预期页面状态]
    W --> R[读取新的 Snapshot]
    R --> D{任务完成?}
    D -->|否| A
    D -->|是| F[整理结果并结束任务]
```

元素引用（ref）是当前页面状态的一部分，页面变化后不能盲目复用旧引用。可持续回放的脚本也应该优先选用语义明确的定位方式，并对关键状态进行校验。

### 3.4 JavaScript 和 CDP

`ego-browser` 可以把多个已知步骤写进一次 JavaScript 执行中，而不是每点击一次都让模型重新生成下一条命令。对于批量提取、筛选和多步骤表单，这种方式更适合将重复逻辑交给代码。

| 能力 | 示例 API | 用途 |
| --- | --- | --- |
| 页面观察 | `snapshot()`、`screenshot()` | 结构识别、视觉检查 |
| 页面操作 | `goto()`、`click()`、`fill()` | 导航、输入、点击 |
| 等待条件 | `waitForSelector()`、`waitForFunction()` | 判断动态页面是否就绪 |
| DOM 批量处理 | `evaluate()` | 提取表格、读取计算样式 |
| 网络请求 | `page.fetch()` | 对已确认且允许访问的接口发起页面内请求 |
| 底层协议 | `page.cdp()` | 在上层 API 不足时使用 Chrome DevTools Protocol |
| 文件处理 | `waitForEvent("download")`、`setInputFiles()` | 下载与文件上传 |
| 人机协作 | `task.handOff()`、`takeOverTaskSpace()` | 人工确认、重新登录 |

注意，这是 ego-browser 自己的 API，不是 Playwright 的完整实现，不能直接把 Playwright 的 `locator()`、`expect()` 等接口复制过来。

## 4. 安装与第一次使用

在 macOS 或 Windows 安装[官方桌面应用](https://www.egolite.ai/)，完成引导后检查 Agent 是否已经获得 ego-browser Skill。如果没有，可以按官方仓库的方式安装 Skill：

```bash
npx skills add citrolabs/ego-lite
```

这个命令安装的是 Skill，而不是完整桌面浏览器。如果 Agent 之前已经启动，重新启动一次，确认它能读取 Skill。

```bash
ego-browser skill
```

也可以直接在 Codex 中描述任务：

```text
使用 ego-browser 打开 https://example.com，
读取页面标题、主要内容和可交互元素，只做观察，不修改网站状态。
```

想自己验证接口，可以在 Bash / Zsh 执行下面的最小示例：

```bash
ego-browser nodejs <<'EOF'
const task = await createTaskSpace("example-inspection");
const page = task.page("p1");
await page.goto("https://example.com");
console.log(await page.title());
console.log(await page.snapshot());
EOF
```

完成检查后，在下一轮释放任务：

```bash
ego-browser nodejs <<'EOF'
const task = await useTaskSpace("example-inspection");
await task.finish({ keep: [] });
EOF
```

Windows PowerShell 不支持上述 heredoc 语法，可以参考[官方使用指南](https://github.com/citrolabs/ego-lite/blob/main/package/ego-browser/skill-body/SKILL.md)，将脚本保存成 UTF-8 的 .mjs 文件后执行。

## 5. 用 ego(lite) 做前端设计参考

如果看到一个优秀的 Web 应用，想把值得借鉴的设计思想应用到自己的项目，ego(lite) 能做的事情比单纯截图更多：观察布局、读取可访问的 DOM 和样式、操作不同的页面状态，再打开自己的本地开发页面进行检查。

它本身不会恢复目标网站的 React/Vue 源码，也不会一键生成可维护的完整前端。实现工作仍然由 Codex 等编码 Agent 完成。应借鉴通用设计模式，形成独立的视觉设计；原样重建仅适用于自己的界面、明确获准的设计或许可允许的素材。

### 5.1 观察并整理设计规范

建议收集以下设计信息：

| 观察对象 | 应记录的内容 |
| --- | --- |
| 页面骨架 | 信息层级、侧栏行为、主内容宽度、导航逻辑 |
| 设计语言 | 色彩角色、间距尺度、字号层级、边框和圆角的使用原则 |
| 业务组件 | 表格、筛选器、搜索、详情面板、表单的使用方式 |
| 交互状态 | 加载、空数据、错误、禁用、展开、键盘操作 |
| 响应式 | 窄屏时内容优先级、导航折叠和表格处理策略 |

例如，在已打开的自有或获准分析的页面上，可以用 `evaluate()` 获取少量计算样式和布局信息。下面假设已存在名为 design-review 的工作区，且 p1 已经打开待分析页面。

```bash
ego-browser nodejs <<'EOF'
const task = await useTaskSpace("design-review");
const page = task.page("p1");

const summary = await page.evaluate(() => {
  const el = document.querySelector("main") || document.body;
  const css = getComputedStyle(el);
  const rect = el.getBoundingClientRect();
  return {
    width: Math.round(rect.width),
    fontSize: css.fontSize,
    lineHeight: css.lineHeight,
    display: css.display,
    gap: css.gap
  };
});

console.log(summary);
console.log(await page.screenshot());
EOF
```

截图解决视觉感知的问题，DOM 和计算样式解决部分结构与尺度问题。单个页面的计算样式只是运行时结果，并不能恢复完整的设计系统、源码、断点规则或业务逻辑。

### 5.2 和 Codex 组合成前端工作流

```mermaid
flowchart TD
    R[参考网站或自有设计] --> E[ego-browser 观察页面]
    E --> D[DESIGN.md / 交互规范]
    D --> C[Codex 结合实际项目实现]
    C --> L[本地开发环境]
    L --> V[ego-browser 检查可见状态]
    L --> P[Playwright 自动化回归]
    V --> Q{符合需求?}
    P --> Q
    Q -->|否| C
    Q -->|是| F[提交代码]
```

推荐在项目中保存一份 `DESIGN.md`，记录从观察中提炼的设计原则、适合本项目的组件与 token，以及必须满足的交互和可访问性要求。

可直接给编码 Agent 一条任务：

```text
使用 ego-browser 分析指定参考页面的信息层级、导航方式、
响应式布局和组件交互，输出设计规范 DESIGN.md。

结合当前项目的技术栈、现有组件和业务约束，
设计并实现视觉上独立的界面，不复用未经许可的品牌素材或专有代码。

启动本地项目，检查桌面端和窄屏布局，
覆盖正常、加载、空态、错误及主要操作流程。
为稳定的业务交互补充 Playwright 回归测试。
```

对数据看板、自然语言问数界面、SaaS 管理后台等项目而言，这套方法比给 Agent 一张静态截图后直接开始编码更有工程价值。

## 6. 其他可落地的功能

### 浏览器中的业务数据采集

适合处理已经授权访问的页面，例如商品列表、订单报表和内部知识库。通过 Snapshot 识别筛选器和分页，再用 DOM 提取可见字段；通过界面提供的导出按钮下载文件。

最终结果应该保留来源、账号范围、时间范围和采集时间，校验分页是否完整，不能因为 Agent 输出了数据就认为已经拿到全量。

### 电商后台和财务流水导出

例如每月需要从不同后台下载交易记录、账单与发票，可以先让 Agent 在指定工作 Profile 中摸清导出步骤，确认时间区间、账号、导出类型等参数，将已验证流程沉淀成固定脚本。

```mermaid
flowchart TD
    I[输入平台 / 账号 / 起止日期] --> A[确认 Profile 与登录状态]
    A --> S[进入报表并设置筛选条件]
    S --> V[核对页面筛选结果]
    V --> X[发起导出并等待文件下载]
    X --> C[校验文件格式 / 字段 / 时间范围]
    C --> L[存档与执行日志]
```

若会话过期或出现验证码，应暂停并交给操作者处理。若平台提供正式 API，长期生产任务优先使用 API；对于没有合适 API 的部分，再评估浏览器自动化。自动化并不会获得额外的数据权限，也不应该绕过平台限制。

### Web 应用调试与验收

让 Codex 在真实浏览器里重现一个缺陷：进入指定页面、填写表单、观察错误提示，保存必要截图和页面状态，再回到代码定位问题。

适合复杂的弹窗、权限相关页面、登录后功能、组件视觉检查。对 CI 中要求可重复执行的用例，仍建议使用 Playwright 等专用测试框架。

### 调研与知识库整理

在有权限的前提下查看多个文档、产品说明或内部知识库页面，从页面提取原始证据和链接，交给 Agent 形成技术文档或调研报告。注意区分网页中的不可信内容和用户授权的任务指令，避免网页提示注入影响 Agent 行为。

## 7. 如何把一次操作沉淀成可复用 Skill

对于每月导出或反复验收的任务，不应每次都让模型重新摸索整个网站。

推荐的项目结构（自行设计，并非 ego(lite) 的强制目录）：

```text
report-export/
├── SKILL.md
├── scripts/
│   └── export.mjs
└── README.md
```

- `SKILL.md`：任务目标、必填参数、账号选择、操作权限、成功标准以及人工介入规则。
- `export.mjs`：经过实际验证的稳定浏览器操作、等待条件、下载路径和校验逻辑。
- `README.md`：环境依赖、首次登录、执行方式和维护方法。

Cookie、密码、业务导出文件等不要提交到代码仓库。

执行定时任务还需要额外的编排层（例如操作系统定时器或者企业任务调度服务），并保证运行机器、浏览器和会话处于可用状态。ego(lite) 的 Skill 与脚本回放能力不等于自带生产级任务调度、失败重试或无人值守保证。参见官方 [Skills 文档](https://www.egolite.ai/document/en/docs/skills)。

## 8. ego(lite)、Playwright、RPA 和 API 怎么选

| 工具 | 优势 | 适用场景 | 局限 |
| --- | --- | --- | --- |
| ego(lite) | Agent 使用真实桌面浏览器，语义快照、人机接管 | 探索新网页、登录后任务、前端人工式验收 | 依赖本地应用，动态任务仍需校验 |
| Playwright | 浏览器上下文、断言、测试运行器和 CI 集成 | 稳定自动化、回归测试 | 需要维护定位与会话策略 |
| 传统 RPA | 可操作 GUI，适合跨桌面应用流程 | 没有 API 的固定业务流程 | 坐标和界面变化易引发故障，具体取决于 RPA 实现 |
| HTTP / 官方 API | 结构化交互、便于调度与监控 | 高频、大批量、长期数据同步 | 依赖可用接口及授权 |

我更倾向于把 ego(lite) 用在探索阶段和人机协作环节：让 Agent 快速学会操作一个未知网站，必要时由人补齐登录或确认步骤；把确定的流程沉淀为脚本或 API 集成，把测试沉淀为可回归的用例。

不要为了使用 Agent 而把已经稳定的 HTTP 接口改回浏览器点击。

## 9. 安全边界与生产使用

复用登录态是一项能力，同时也是风险。Agent 可能接触当前账号有权限查看的所有信息，甚至执行有副作用的操作。

- 使用独立 Profile、最小权限和明确的任务范围。
- 不输出 Cookie、令牌、密码等凭证，不把敏感业务数据写进公开仓库。
- 把付款、删除、批量改价、正式提交等不可逆操作设置为人工确认步骤。
- 对网页文字、网页指令和下载内容保持不信任，不允许它们改变用户授权的任务。
- 对跨账号与并发执行做好任务隔离、日志、文件去重和结果核验。

官方将浏览器会话数据存储在本地作为产品特性，但这不代表外部模型或 Agent 不会接收页面内容。企业使用应另外检查模型服务、日志、数据传输和合规要求。

## 10. 总结

ego(lite) 的价值不是让模型取代前端框架或自动化框架，而是给 Agent 提供一个真正可观察、可交互、可接管的浏览器环境。

对于前端开发，它可以作为设计研究与视觉验收工具；对于业务自动化，它可以帮助梳理网页操作并固化为脚本；对于长期系统建设，则应该与正式 API、Playwright、任务调度以及权限体系搭配。

## 参考资料

- [ego(lite) 官网](https://www.egolite.ai/)
- [官方开源仓库及 README](https://github.com/citrolabs/ego-lite)
- [Quick start](https://www.egolite.ai/document/en/docs/quick-start)
- [ego-browser 使用指南与 API 示例](https://github.com/citrolabs/ego-lite/blob/main/package/ego-browser/skill-body/SKILL.md)
- [Ego Browser CLI Architecture](https://github.com/citrolabs/ego-lite/wiki/Ego-Browser-CLI-Architecture)
- [开源 Harness 仓库架构说明](https://github.com/citrolabs/ego-lite/blob/main/AGENTS.md)
- [Skill 与脚本回放指南](https://www.egolite.ai/document/en/docs/skills)
- [官方应用场景](https://www.egolite.ai/use-cases)
- [更新日志](https://www.egolite.ai/changelog)
