---
title: "Hermes 飞书通道怎么收工具"
description: "飞书自建应用接 Hermes 后，默认几乎是完整 Agent。把 platform_toolsets.feishu 当成白名单，锁掉终端和文件，只留问答和受控问数入口。"
pubDate: 2026-09-08
updatedDate: 2026-09-08
tags: ["Hermes", "飞书", "Agent", "安全", "Gateway"]
toc: "side"
mermaid: true
---

把 [Hermes Agent](https://hermes-agent.nousresearch.com/) 接到飞书自建应用之后，私聊里的每个人用的是**同一套工具**。默认预设 `hermes-feishu` 几乎等于完整 CLI：终端、改文件、管 Skill、浏览器都在。同事说一句「帮我执行」，模型真的会去调。

如果这个 Bot 只想做两件事——**普通问答**和**问数**——必须在飞书通道上收工具。口头约定和 `SOUL.md` 都锁不住。

> [!NOTE]
> 下文以 Hermes 文档和 `platform_toolsets` 的实现为准：飞书键名是 `feishu`，名单是白名单，MCP 要另外处理。改的是跑飞书网关的那份 `~/.hermes/config.yaml`，改完要重启 gateway。

## 先分清两套入口

```mermaid
flowchart TB
    subgraph feishu [飞书自建应用]
        U[同事私聊]
        F[hermes-feishu 工具集]
        U --> F
    end

    subgraph cli [服务器 CLI]
        You[你自己 SSH]
        C[hermes-cli 完整工具]
        You --> C
    end

    F -->|应收成| Q[问答 + 受控问数]
    C -->|可保留| Full[终端 / 文件 / Skill]
```

Hermes **没有**「管理员在飞书里能操作、别人只能聊天」这种分人开关。锁的是**整条飞书通道**。你要运维，走服务器上的 CLI，不要走这个应用。

Skill 也是按配置档走的：写进云上 `~/.hermes/skills/` 的问数 Skill，这个 Bot 的所有用户都能用。长期记忆同样共用，多人使用建议关掉 `memory`。

## `platform_toolsets` 是白名单

`hermes tools` 会把各平台启用的 toolset 写进 `config.yaml` 的 `platform_toolsets`。对某个平台来说：**列表里有的才开，没写的就关。** 注释不会禁用任何东西。

键名是 `feishu`，不是 `hermes-feishu`。没配覆盖时，飞书会回落到完整预设。

只留网页搜索的例子：

```yaml
platform_toolsets:
  feishu:
    - web
```

这表示飞书用户还能 `web_search` / `web_extract`，但没有 `terminal`、`file`、`skills`、`browser`、`code_execution`、`cronjob`、`memory`。

普通问答其实不需要搜索。飞书侧可以一个内置 toolset 都不留：

```yaml
platform_toolsets:
  feishu:
    - no_mcp
```

`no_mcp` 是哨兵：关掉该平台上的全部 MCP。若问数走某个 MCP，不要写 `no_mcp`，把那个 server 名写进名单，当作 MCP 白名单。

## 单靠这一段还关不干净

| 点 | 说明 |
| --- | --- |
| 写到哪 | 必须是**飞书网关进程**的 `HERMES_HOME`，不是你笔记本上的 Hermes |
| 重启 | 改完重启 gateway，否则还是旧工具表 |
| MCP | 默认仍会注入已启用的 MCP；不写 `no_mcp`、也不写 server 名，MCP 还在 |
| `web` | 还能搜网、抓网页 |
| `hermes tools` | 再用 UI 勾选，可能把名单改回去 |
| 插件 toolset | 新装的插件有时会默认出现，改完要在飞书里复核 |

建议在飞书私聊实测：

- 「帮我执行 `ls /`」→ 不应真的跑命令
- 「改一下 skill / 记住我是谁」→ 不应写磁盘或 `MEMORY.md`

全局 `agent.disabled_toolsets` 会从**所有**平台（含 CLI）拿掉对应工具。只想锁飞书时，用 `platform_toolsets.feishu`，不要误伤 CLI。

## 问数不要靠 curl

收工具之后常见冲突：问数 Skill 用 `terminal` + `curl` 调内部 HTTP。飞书一关终端，问数也断了。

问数应走**专用入口**，例如只暴露 `ask_data` 的 MCP，再把该 server 名写进 `platform_toolsets.feishu`。数字、缺指标/缺时间、可见成员仍由问数服务判定；Hermes 只负责把用户原话送进去、把卡片送出来。

谁能进这个应用，另外用白名单：

```bash
FEISHU_ALLOWED_USERS=ou_xxx,ou_yyy
FEISHU_GROUP_POLICY=disabled
```

名单为空，等于能搜到机器人的人都能聊。群聊建议先关，只开私聊。

## 最小清单

1. 编辑云上网关的 `config.yaml`，给 `platform_toolsets.feishu` 写白名单。
2. 处理 MCP：要么 `no_mcp`，要么只留问数那个 server。
3. 重启 Hermes gateway。
4. 配 `FEISHU_ALLOWED_USERS`。
5. 用飞书私聊验证终端、文件、Skill 都调不起来，问数和问答仍可用。

这样飞书 Bot 才是「问答 + 问数助手」，而不是架在公司服务器上的全能 Agent。
