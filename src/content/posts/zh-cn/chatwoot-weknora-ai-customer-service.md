---
title: "用 Chatwoot 和 WeKnora 搭建企业智能客服"
description: "从一次换货咨询出发，拆解 Chatwoot 的会话管理和 WeKnora 的知识检索，设计一套能查政策、核对订单、及时转人工的自托管客服方案。"
pubDate: 2026-12-29
tags:
  - AI
  - Agent
  - RAG
  - 智能客服
  - 开源项目
  - Shopify
lang: zh-cn
toc: side
mermaid: true
---

> 这件衣服小了，能换大一码吗？寄回去的运费谁出？

假设某服装品牌的美国站规定，符合条件的订单首次换码免退回运费。客服机器人查到这条政策，直接告诉顾客“可以免费换”。一分钟后，人工客服打开订单，发现这已经是第二次换货。

机器人找对了文档，却把有条件的优惠当成了这笔订单的结论。它漏掉的是一个只存在于订单记录里的事实。

要回答这位顾客，得先把三份信息对上。**Chatwoot 记录顾客说了什么，WeKnora 找出哪条政策适用，订单系统确认这笔交易满足哪些条件。** 三者之间还需要一个服务，决定何时追问、何时答复、何时请人接手。

本文依据 [Chatwoot v4.21.0][cw-version] 和 [WeKnora v0.9.3][wk-version] 的公开接口与源码给出集成方案。店铺政策和对话均为虚构示例，文中的验收项可供部署时逐项验证。

## 一、两个项目各自解决什么问题

### Chatwoot 管理一段对话的完整过程

[Chatwoot][chatwoot] 是可以自托管的开源客服平台。顾客从网站、邮件、WhatsApp 或 Instagram 发来消息，客服可以在同一个工作台里查看历史、分配会话、添加内部备注和跟进处理结果。

理解它的三个对象，就能看懂后面的接口。

| 对象 | 在电商场景里的含义 |
| --- | --- |
| Inbox | 接待消息的渠道，例如美国站网页客服或售后邮箱 |
| Conversation | 一次咨询，保存会话状态、消息和负责处理的人 |
| AgentBot | 绑定到收件箱的外部机器人，通过 Webhook 接收事件，再调用 API 回复 |

Chatwoot 用 Ruby on Rails 提供业务接口，Vue 3 实现坐席工作台和网页聊天组件，PostgreSQL 存储业务数据，Sidekiq 和 Redis 处理消息投递等后台任务。

自托管[社区版][community]包含共享收件箱、自动化和报表，也支持[外部 AgentBot][agentbot]。接入自己的模型和知识库无需购买内置的 Captain AI。若需要 SSO、SLA 策略或审计日志，选型时要单独核对商业版本。

### WeKnora 把商品资料和政策变成可检索的证据

腾讯开源的 [WeKnora][weknora] 用 Go 提供后端服务，Vue 3 提供管理界面，Python 服务负责文档解析。它支持文档、FAQ 和 Wiki，也可以接入自托管模型。

顾客说“穿着勒”，手册里写的是“尺码偏小”。向量检索可以把两种表达联系起来。顾客同时提到款号 `SH-204`，关键词检索更容易保留这个精确线索。WeKnora 可以合并两路结果，再通过重排序选出相关片段。

如果需求只是在帮助中心回答公开 FAQ，WeKnora 自带的[网页聊天组件][embed]就可以先做验证。需要人工接管、跨渠道协作和客服报表时，我会在网站上只放 Chatwoot 的浮窗，让顾客从头到尾留在同一段对话里。

## 二、用一个接入服务连接两套系统

在上述版本中，WeKnora 的[内置聊天渠道][im]尚未包含 Chatwoot，社区在 [Issue #3308][issue] 讨论过原生适配。现有的 Webhook 和 HTTP API 已经足够搭建一个独立的接入服务，两边都可以保留原有源码。

```mermaid
flowchart TD
    A["顾客在 Chatwoot 发来消息"] -->|"AgentBot 回调"| B["接入服务核对会话与意图"]
    B -->|"询问通用规则"| C["WeKnora 检索公开政策"]
    B -->|"要求确认具体订单"| D["验证买家并查询售后记录"]
    D -->|"带上订单条件"| C
    C --> E{"证据能否支持回答"}
    E -->|"条件齐全"| F["生成答复并复核会话状态"]
    E -->|"缺少必要信息"| G["向顾客追问"]
    E -->|"规则不明或冲突"| H["转入人工队列"]
    B -->|"指定人工或例外审批"| H
    F -->|"仍由机器人处理"| I["在 Chatwoot 原会话回复"]
    G --> I
    H -->|"坐席接手"| I
```

订单查询按需执行。顾客询问通用政策时，不必要求登录。查具体订单时，先核对归属，只把渠道、地区、换货次数等必要条件交给模型。

接入服务可以从一个 HTTP 入口和一个后台任务开始。在 Chatwoot 的 `Settings → Bots → Add Bot` 填入服务的 Webhook 地址，再到目标 Inbox 的 `Bot Configuration` 绑定机器人。保存好两份用途不同的凭据，Webhook Secret 用来验证事件来源，Bot Token 用来以机器人身份调用 Chatwoot。具体配置见 [AgentBot 指南][bots]。

### 接到消息后，先判断是否轮到机器人

绑定默认机器人的收件箱会将新会话标记为 `pending`。进入 `open` 的会话由人工处理。接入服务需要显式执行这个分工，因为[事件监听器][events]仍可能把后续消息推给机器人。

1. 用原始请求体和时间戳验证 [Webhook 签名][verify]。只有在 `pending` 会话中收到 `message_created` 事件，且消息满足 `message_type=incoming` 和 `private=false` 时，才考虑自动答复。
2. 用账号 ID 和消息 ID 去重，任务持久化成功后尽快返回 `2xx`。让后台任务调用检索和模型，避免在回调请求里等待生成。
3. 按会话顺序处理普通消息。顾客连续发送“换大一码”“寄回运费呢”时，合并上下文后再回答。
4. 无论是追问还是正式答复，发给顾客前都重读会话状态。若已转人工或出现更新的客户消息，丢弃旧草稿。

回调和生成需要分别设置超时。Chatwoot 这一版的 [Webhook 默认超时][timeout]为 5 秒，可以调整。接入服务确认收件后，后台模型仍可能卡住。要为后台任务另设处理时限，超时就转人工，否则顾客的消息可能一直停在机器人队列。

## 三、检索到一条政策，能不能直接回复？

WeKnora 提供了两种适合客服的[知识接口][wk-api]。

| 接口 | 返回内容 | 适用场景 |
| --- | --- | --- |
| `POST /api/v1/knowledge-chat/:session_id` | 在指定会话里流式生成回答 | 快速验证 FAQ，保存 Chatwoot 与 WeKnora 的会话映射 |
| `POST /api/v1/knowledge-search` | 一次性返回原文片段和检索信息 | 自己管理上下文，需要结合订单事实决定如何答复 |

换货咨询适合第二种。接入服务按 `account.id + inbox.id` 找到品牌及其获准使用的知识库。若同一个收件箱服务多个站点，还要通过可信的店铺标识确定适用范围。地区不明确时先追问，不能仅凭顾客使用英语就套用美国站政策。

为每个品牌准备仅有 `retrieve` 权限、限定公开知识库的密钥。下面的请求只包含检索所需的业务词，运行前把环境变量配置为自建服务地址、检索密钥和实际知识库 ID。示例使用 `jq` 构造请求体。

```bash
curl --fail-with-body -sS "$WEKNORA_URL/api/v1/knowledge-search" \
  -H "X-API-Key: $WEKNORA_RETRIEVE_KEY" \
  -H 'Content-Type: application/json' \
  --data "$(jq -n --arg kb "$PUBLIC_KB_ID" '{
    query: "美国站 SH-204 换码 运费由谁承担",
    knowledge_base_ids: [$kb],
    match_count: 5
  }')"
```

返回值里的 `data[]` 包含原文 `content`、标题 `knowledge_title`、文档 ID 和分数。接入服务还要读 `meta.rerank.outcome`。

| 重排结果 | 代表什么 | 涉及费用时的建议 |
| --- | --- | --- |
| `ok` | 有候选达到阈值 | 核对地区、生效日期、例外条款和订单条件 |
| `threshold_degraded` | 降低阈值后才有结果 | 追问缺失条件，或供坐席参考 |
| `fallback_top1` | 全部候选都未过阈值，仍保留最高分的一条 | 禁止据此承诺免运费 |
| `no_candidates`、`model_error` | 没有召回候选，或重排模型调用失败 | 分别排查知识缺口和模型故障，必要时转人工 |

这解释了为什么 `data.length > 0` 不能作为自动回复的开关。即使结果是 `ok`，一句“首次换码免退回运费”也只能支持带条件的答复。参见 [WeKnora 的重排诊断说明][rerank]。

还有一个容易误用的参数。`knowledge_base_ids` 和 `knowledge_ids` 取并集，同时传入整库和其中一篇文档，会把检索范围扩展到整库。WeKnora 的[权限校验][scope]还会拒绝用绑定了知识库白名单的密钥直接指定文档 ID。对外服务只传服务端选定的公开库 ID，赔偿上限、例外审批和内部话术放在坐席专用库里。

## 四、把问政策、查订单和申请例外分开

回到开头的对话。假设顾客来自美国站，公开政策只明确了首次换码的运费安排。

| 顾客说了什么 | 服务需要做什么 | 顾客看到什么 |
| --- | --- | --- |
| “能换大一码吗？寄回运费谁出？” | 检索商品和换码条款 | “符合条件的首次换码可免退回运费。想确认这笔订单是否适用，请先登录查看订单。” |
| “登录了，上次已经换过一次。” | 校验订单归属，从售后系统核对已完成的换货记录 | “查到这笔订单已有一次换货记录。第二次换码的运费需要客服确认。” |
| “上次是你们发错了，能通融一下吗？” | 停止自动答复，转人工并写入客户陈述与待核实事项 | 客服在原对话里继续处理，顾客无需重新描述经过 |

“已有一次换货记录”是系统查到的事实。“上次发错了”是顾客的陈述。内部备注要把两者分开。若上次确实是商家发错货，客服还要确认那次换货是否占用了免费换码次数。

### Shopify 有三个独立的接入点

- **网站聊天窗口。** 创建 Website Inbox，将 Chatwoot 的浮窗脚本装到 Shopify 主题中，就能先验证咨询和转接流程。
- **坐席订单侧栏。** [原生 Shopify 集成][shopify]按联系人邮箱或手机号匹配订单，只读展示付款与履约状态。按[自建应用接入指南][stores]，每个工作区可接一家店。多店铺团队要提前决定是否分工作区。
- **机器人查单。** 顾客在聊天框里填了邮箱，仍需验证身份和订单归属。可使用 [Shopify Customer Account API][buyer] 读取已登录买家自己的订单。若换货记录保存在独立售后系统，就通过后端关联已验证的订单，只返回判断需要的字段。

第一期可以只开通只读查询。退款、补发和费用豁免继续走已有审批流程。只有收到交易系统成功回执，才能向顾客确认“已退款”。

## 五、转人工时，如何让还在生成的 AI 回复停下来

下面三个操作共用 Chatwoot 会话路径 `/api/v1/accounts/{account_id}/conversations/{conversation_id}`，由接入服务通过 `Authorization: Bearer <BOT_TOKEN>` 以[机器人身份][bot-auth]调用。

| 操作 | HTTP 请求 | 用途 |
| --- | --- | --- |
| [读取会话][conversation] | `GET` 会话路径 | 核对最新状态 |
| [发送消息][messages] | `POST` 会话路径下的 `/messages` | 发送公开答复或添加内部备注 |
| [转人工][status] | `POST` 会话路径下的 `/toggle_status` | 明确传入 `{"status":"open"}` |

公开回复时，向 `/messages` 发送 `{"message_type":"outgoing","private":false,"content":"请问您在哪个站点下单？"}`。确认发送结果后再标记该消息已经处理。若请求超时且不确定发送结果，先核对历史记录，避免重试时重复打扰顾客。

转人工时先取消待发送的自动回复，将仍处于 `pending` 的会话切到 `open`，再补充内部备注。即使摘要生成失败，人工队列也应收到会话。`open` 表示可以由人工处理，具体由谁接单还取决于团队的分配规则。下面这条给坐席的备注同样发到 `/messages`。

```json
{
  "message_type": "outgoing",
  "private": true,
  "content": "客户希望再次换大一码并免退回运费。已查到一次换货记录。客户称上次发错货，原因待核实。请确认是否适用例外条款，尚未承诺费用减免。"
}
```

Chatwoot 的[消息构建逻辑][private]默认把 `private` 设为 `false`。建议在接入服务里拆开“发送客户回复”和“写内部备注”两个操作，由程序固定可见范围。让模型负责撰写内容，避免让它选择谁能看到这条消息。

还有一种值得专门测试的情况。顾客先问换货条款，几秒后又说“转人工”。此时第一条消息的模型请求可能还在运行。

```mermaid
sequenceDiagram
    participant C as Chatwoot
    participant S as 接入服务
    participant W as 知识检索与生成
    C->>S: 顾客咨询换货政策
    S->>W: 请求生成答复
    C->>S: 顾客要求转人工
    S->>S: 标记停止自动回复
    S->>C: 设置 open 并写内部备注
    W-->>S: 第一条答复延迟返回
    S->>C: 复核会话状态
    C-->>S: open
    S->>S: 丢弃旧草稿
```

转人工指令应当能打断正在生成的任务。可以给每段会话维护一个轮次号，新消息到达或接管时递增，旧任务就算晚到也会因轮次不符而失效。发送前再查一次状态能缩小并发冲突窗口，仍要记录偶发的重复发送，方便追查。

## 六、第一版怎样验收

选一个品牌、一个网站收件箱和一套已审核的政策。先在测试环境回放脱敏的历史对话。接入真实咨询后，初期只在内部备注里显示建议和依据，交由客服审核发送。确认哪些问题能稳定回答后，再逐类放开自动回复。

| 测试场景 | 期望行为 |
| --- | --- |
| 两个品牌的同款商品适用不同政策 | 只能检索当前品牌的公开知识，找不到时不跨库补答案 |
| 检索返回一条结果，重排状态为 `fallback_top1` | 不承诺免费换货，追问或转人工 |
| 访客提供了他人的邮箱和订单号 | 不返回订单详情，要求完成身份验证 |
| 同一条 Webhook 重复送达 | 对同一条普通咨询只处理一次、回复一次 |
| 模型生成期间顾客要求人工 | 原会话进入人工队列，旧草稿失效 |
| 内部备注写入失败 | 人工仍可接单，备注内容不会变成公开消息 |

试点时我会把两类错误单独统计。**错误承诺率**看抽检的自动答复里，有多少缺乏依据却承诺退款、免运费或时效。**漏转人工率**看人工标注为必须转接的对话里，有多少仍由机器人继续处理。

最后，把转人工的原因带回日常维护。顾客问“发错货算不算用过一次免费换码”，政策没有写，就请负责人补充条款。政策写清楚了，接口却查不到上次换货原因，就补齐售后记录。两种情况在客服报表里都会记作转人工，下一步该做的事却完全不同。

[cw-version]: https://github.com/chatwoot/chatwoot/tree/v4.21.0
[wk-version]: https://github.com/Tencent/WeKnora/tree/v0.9.3
[chatwoot]: https://github.com/chatwoot/chatwoot
[community]: https://www.chatwoot.com/open-source
[agentbot]: https://www.chatwoot.com/features/chatbots
[weknora]: https://github.com/Tencent/WeKnora/blob/v0.9.3/website-docs/01-getting-started/01-introduction.md
[embed]: https://github.com/Tencent/WeKnora/blob/v0.9.3/website-docs/03-features/13-embed-channel.md
[im]: https://github.com/Tencent/WeKnora/blob/v0.9.3/internal/handler/im.go#L17-L21
[issue]: https://github.com/Tencent/WeKnora/issues/3308
[bots]: https://www.chatwoot.com/hc/user-guide/articles/1677497472-how-to-use-agent-bots
[events]: https://github.com/chatwoot/chatwoot/blob/v4.21.0/app/listeners/agent_bot_listener.rb
[verify]: https://www.chatwoot.com/hc/user-guide/articles/1677693021-how-to-use-webhooks
[timeout]: https://github.com/chatwoot/chatwoot/blob/v4.21.0/lib/webhooks/trigger.rb#L65-L124
[wk-api]: https://github.com/Tencent/WeKnora/blob/v0.9.3/website-docs/04-api/02-api-chat.md#L412-L504
[rerank]: https://github.com/Tencent/WeKnora/blob/v0.9.3/website-docs/04-api/01-api-overview.md#L328-L338
[scope]: https://github.com/Tencent/WeKnora/blob/v0.9.3/internal/types/tenant_api_key.go#L389-L404
[shopify]: https://www.chatwoot.com/features/shopify-integration
[stores]: https://www.chatwoot.com/hc/user-guide/articles/1793013318-connect-your-shopify-store-using-your-own-app-b46e428e
[buyer]: https://shopify.dev/docs/api/customer/latest
[conversation]: https://developers.chatwoot.com/api-reference/conversations/conversation-details
[messages]: https://developers.chatwoot.com/api-reference/messages/create-new-message
[status]: https://developers.chatwoot.com/api-reference/conversations/toggle-status
[private]: https://github.com/chatwoot/chatwoot/blob/v4.21.0/app/builders/messages/message_builder.rb#L8-L14
[bot-auth]: https://github.com/chatwoot/chatwoot/blob/v4.21.0/app/controllers/concerns/access_token_auth_helper.rb#L1-L35
