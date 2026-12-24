---
month: 202612
week: 4
date: 2026-12-24
type: 动态解读
slug: Claude56-StructuredOutputs
---

# JSON 不再保证对得上 schema：Claude Opus 5.6 和 Sonnet 5.6 启用 Structured Outputs v2，对不上时直连 API 仍返回 200，只多一个 stop reason `schema_enforcement_failed`，失败响应照常计费，Bedrock 改成 400，OpenAI 兼容层把它报成 `length`

你有没有过这种体验：管线里让模型按 schema 吐 JSON，代码直接解析，从来没想过这一步会失败。Claude 从 2025 年 11 月推出 structured outputs 时，发布说明写的就是「guaranteed schema conformance」。12 月 21 日 Opus 5.6 和 Sonnet 5.6 上线，这个保证没了。**问题是：保证取消以后，失败长什么样、在哪里能被看见、要花多少钱，以及自己的 harness 要补哪些检查。**

这篇看的是 Anthropic 官方 changelog [Structured outputs change on Claude Opus 5.6 and Claude Sonnet 5.6](https://claude.com/changelog/structured-outputs-v2)（2026-12-21）、Structured outputs 文档及其 [Troubleshooting](https://platform.claude.com/docs/en/build-with-claude/structured-outputs/troubleshooting)、[Schema rules](https://platform.claude.com/docs/en/build-with-claude/structured-outputs/schema-rules)、[Claude 5.5 and earlier](https://platform.claude.com/docs/en/build-with-claude/structured-outputs/earlier-models) 子页、[Strict tool use](https://platform.claude.com/docs/en/agents-and-tools/tool-use/strict-tool-use)、[Stop reasons](https://platform.claude.com/docs/en/build-with-claude/handling-stop-reasons)、[OpenAI SDK compatibility](https://platform.claude.com/docs/en/cli-sdks-libraries/libraries/openai-sdk)、[Opus 5.6 migration guide](https://platform.claude.com/docs/en/models/opus-5-6/migration-guide)，以及二手报道 [Notebookcheck](https://www.notebookcheck.net/Anthropic-announces-Claude-5-6-kills-guaranteed-JSON-outputs-and-bills-you-when-it-fails.1485918.0.html)（2026-12-22）和 [HN 讨论](https://news.ycombinator.com/item?id=51022703)（抓取时 590 分、186 条评论）。看完我的感受是：**官方措辞比媒体温和，失败被定义为「in rare cases」，但它自己也承认没有给出失败率；真正危险的不是失败本身，而是失败在好几个入口被伪装成正常结束或长度截断，下游 agent 框架已经开始报这类 bug。**

## 核心摘要

Claude Opus 5.6 和 Claude Sonnet 5.6 使用 Structured Outputs v2，官方 changelog 称之为 breaking change：API 不再保证响应符合你的 schema，JSON outputs（`output_config.format`）和 strict tool use（`strict: true`）都受影响。响应对不上 schema 时，直连 API 返回 HTTP 200，`stop_reason` 为新增的 `schema_enforcement_failed`，`stop_details` 为 `null`；`content` 可能为空，JSON 可能被截断或缺失；失败响应照常计费，批量任务里这一条的结果类型仍是 `succeeded`。范围按版本号而不是发布日期划：文档明确说 Claude Mythos Preview 和版本号 5.5 及以下的所有模型（举例 Claude Haiku 5.5、Claude Fable 5.2）不会返回这个 stop reason，而且带 schema 的请求不会因为模型别名或 `fallbacks: "default"` 被悄悄换到更新的模型。平台差异是：Amazon Bedrock 返回 400（JSON outputs 的错误文案是「the response could not be completed to match the schema」），流式则以 error 结束；OpenAI SDK 兼容层把 `finish_reason` 报成 `length`，和撞到 token 上限一样；Message threads 里失败响应可能留在线程中。官方 SDK 遇到它不会自动重试，Python 和 TypeScript 的 `client.messages.parse()` 在 JSON 被截断时抛校验错误，而且错误信息里不写 stop reason。计费和预算上，官方说响应没有返回的输出也可能计入输出上限，建议 `max_tokens` 留出约为预期输出两倍的空间（含 thinking）。作为交换，5.6 放宽了 schema 复杂度：单个请求最多 256 个 strict 工具（5.5 及以前是 20），可选参数和 union 参数的上限不再适用，`enum` 和 `const` 的输出与 schema 完全一致。

## 信息卡

- **事件**：Claude Opus 5.6 / Sonnet 5.6 的 Structured Outputs v2，结构化输出不再保证符合 schema
- **发布方**：Anthropic
- **时间**：2026-12-21 随 Opus 5.6、Sonnet 5.6 发布；Notebookcheck 报道 2026-12-22；HN 帖发布于 2026-12-23 21:19（台北时间）
- **官方来源**：[changelog](https://claude.com/changelog/structured-outputs-v2) · [Structured outputs](https://platform.claude.com/docs/en/build-with-claude/structured-outputs) · [Troubleshooting](https://platform.claude.com/docs/en/build-with-claude/structured-outputs/troubleshooting) · [Opus 5.6 migration guide](https://platform.claude.com/docs/en/models/opus-5-6/migration-guide)
- **媒体与讨论**：[Notebookcheck](https://www.notebookcheck.net/Anthropic-announces-Claude-5-6-kills-guaranteed-JSON-outputs-and-bills-you-when-it-fails.1485918.0.html) · [HN](https://news.ycombinator.com/item?id=51022703)
- **SDK**：anthropic-sdk-python v2.24.0、anthropic-sdk-typescript sdk-v1.24.0（均 2026-12-21）加入 `schema_enforcement_failed` stop reason
- **归档说明**：12 月 24 日全网热点聚合里 Byron 勾选的一项，本仓库此前没有这篇的笔记

---

## 🎯 为什么这件事值得写

结构化输出是 agent 工程里最底层的契约之一：typed decision、LLM-as-judge 打分、工具参数、抽取管线，都默认「返回的 JSON 一定能解析、字段类型一定对」。过去这个契约由服务端的 grammar 约束兜底，客户端只处理 `max_tokens` 截断和 `refusal` 两种例外。v2 之后多了第三种例外，而且它不是错误码，是一个正常响应里的 stop reason。

另一个值得写的原因是信息落差。媒体标题说「kills guaranteed JSON outputs and bills you when it fails」，官方说「in rare cases」。两边都没有给出失败率，所以判断影响大小只能靠自己在真实流量上统计。

## 🏗️ 前后对比：从强保证到「大多数时候对得上」

| 维度 | Claude 5.5 及以前（含 Fable 5.2、Mythos Preview） | 5.5 之后的模型（Opus 5.6、Sonnet 5.6） |
| ----- | ----- | ----- |
| schema 符合性 | 2025-11 发布时称 guaranteed schema conformance | 不再保证，changelog 称 breaking change |
| 对不上 schema 的信号 | 不返回 `schema_enforcement_failed` | 新 stop reason `schema_enforcement_failed` |
| enum / const | 大小写可能和 schema 不同，请求正常结束 | 输出与 `enum`、`const` 完全一致 |
| 非标准关键字（如 OpenAPI `nullable`） | 大多接受 | 大多返回 400，需要删掉或改写 |
| strict 工具数上限 | 每个请求 20 | 每个请求 256 |
| 可选参数 / union 参数上限 | 24 / 16 | 不再适用 |
| 流式 | 分块更小 | 分块更大，事件间隔最长可达 30 秒 |

触发条件方面，官方只说「in rare cases」，没有公布触发频率，也没有说明哪些 schema 更容易失败。能确定的只有恢复建议：丢弃响应，不要执行其中的工具调用，不要把它放进对话历史，然后由自己的代码重发。

还有一个容易忽略的细节：strict 工具调用对不上 schema，或者点名了一个请求里没有的客户端工具时，5.5 之后的响应可能只是少了几个工具调用，**没有任何错误**，只有少数情况才会停在 `schema_enforcement_failed`。所以不能只盯着新 stop reason，还要检查该出现的工具调用有没有出现。

## 💸 计费、延迟与 `max_tokens` 陷阱

- **失败照常计费。** 文档原文是「You're billed for the response.」。批量结果里这一条标成 `succeeded`，所以按批量状态统计成功数会把失败算进去。官方提供的测试 schema（一个只能无限嵌套的递归 schema）也会正常计费。
- **没返回的输出也占预算。** 文档说响应没有返回的输出也可能计入 `max_tokens`，strict tool use 页进一步说明：对不上的调用可能让「响应没有返回的 thinking」计入输出上限，而且响应里可能不再有 thinking block。媒体把这部分叫「不可见前置文本」，官方原文没有用这个说法，只写了「output / thinking that the response doesn't return」。
- **两倍预算是建议，不是翻倍收费。** 迁移指南和排查页都建议给 `max_tokens` 留出约为预期输出两倍的空间（含 thinking）。HN 上有人把它理解成「花两倍的钱」，这是误读：这是上限设置，不是单价变化。但截断的响应可能在还没到上限时就停了，`stop_reason` 仍是 `max_tokens`，输出可能很短、为空或不完整。
- **后续工具调用会被连带丢掉。** 在 `schema_enforcement_failed` 时，对不上的 strict 工具调用和排在它后面的调用都会被去掉，前面的调用可能还在；流式时这个 block 可能一直保持打开，没有 `content_block_stop`。官方要求只在 stop reason 为 `tool_use` 时执行工具调用。
- **server tools 可能已经执行过。** 排查页提醒 server tools 可能已经运行，重发时可能再跑一次，所以有副作用的 server tool 要自己做幂等。
- **编译期的新限流。** 编译 JSON 输出 schema 时可能返回 429 `schema_compilation_rate_limit_exceeded`（Google Cloud 上 Google 管理的 Claude 和 Bedrock 返回 529），原因之一是发了太多不同的 schema，此时以前编译过的 schema 也可能被拦。编译超时上限为 180 秒。

## 🔌 各平台与 SDK 的行为差异

| 入口 | 失败时的表现 | 风险 |
| ----- | ----- | ----- |
| Claude API 直连 | 200，`stop_reason: "schema_enforcement_failed"`，`stop_details` 为 `null` | 只看 HTTP 状态码会当成成功 |
| Amazon Bedrock | 400，JSON outputs 文案「the response could not be completed to match the schema」；流式以 error 结束，可能不写原因 | 被当成客户端参数错误，重试逻辑直接放弃 |
| OpenAI SDK 兼容层 | `finish_reason` 为 `length`，与撞 token 上限相同 | 被当成截断去加大 `max_tokens`，而原因可能是 schema 对不上 |
| Message threads | 响应可能留在线程里，需要开新线程；已发出部分 strict 工具调用的流以 `error` 事件结束 | 失败响应污染后续上下文 |
| Batch results | 结果类型为 `succeeded` | 统计成功数时漏掉失败 |
| Google Cloud / Vertex、Microsoft Foundry、OpenRouter | 文档只单独写了 Bedrock 的差异，**没有查到**这些入口的专门说明 | 需要自己实测 |

SDK 方面：官方文档写明遇到 `schema_enforcement_failed` 时 SDK 不重试。Python 和 TypeScript 里，`client.messages.parse()` 在 JSON 被截断时抛 `pydantic.ValidationError`（TypeScript 为 `AnthropicError`），错误里不写 stop reason；如果 `content` 里没有 `text` block，`parsed_output` 为 `None` / `null`。所以官方建议改用 `client.messages.create()`，先查 stop reason 再解析。升级 SDK 只是让类型里认识这个值，不会替你处理它。

下游框架已经在报这个问题，以下 issue 多数是读源码对照文档得出的，作者注明没有真实调用复现：

- [NousResearch/hermes-agent#174874](https://github.com/NousResearch/hermes-agent/issues/174874)：未知 stop reason 被映射成 `"stop"`，当成正常回复处理。
- [camel-ai/camel#4661](https://github.com/camel-ai/camel/issues/4661)：失败回复里保留的工具调用会被执行，失败回复还会留在记忆里；流式时被报成 `"stop"`。
- [strands-agents/harness-sdk#7440](https://github.com/strands-agents/harness-sdk/issues/7440)：Python 端返回 `None`，坏掉的 JSON 留在历史里。
- [pydantic/pydantic-ai#19707](https://github.com/pydantic/pydantic-ai/issues/19707)：Bedrock 的 400 被归类为不可重试的客户端错误，批量结果解码会因为未知 stop reason 抛校验错误。

## 🗣️ 为什么放弃强约束：官方没解释，社区在猜

官方 changelog 和文档只描述了行为变化，**没有给出原因**。HN 上的猜测大致分几派：

- **约束解码拖慢推理。** 有评论认为两年前 constrained decoding 对工具调用和结构化输出是必要的，现在模型大多能一次写对语法，继续为所有人承担解码阶段的额外开销不划算，而客户端本来就要自己校验。
- **让模型自己纠错。** 有评论认为 JSON 出错有两种原因：整体理解错了任务，或者只是格式错了，推理时分不清是哪一种；token 屏蔽只解决后一种，还可能打断模型从第一种错误里恢复。这是猜测，没有官方依据。
- **tokenizer 或推理实现变了。** 有人猜新 tokenizer 让逐 token 屏蔽变得困难，也有人提到 batching 或多 token 预测。同样没有依据。
- **反驳「本来就不可能 100%」。** 不少人指出按 grammar 屏蔽非法 token 本来就能保证语法合法，所以这次是主动放弃，而不是承认现实。也有跑过约 1000 万次 OpenAI JSON 请求的用户说，OpenAI 那边的结构化输出也并非每次都对。

HN 上还有一个反复出现的问题：失败率到底是多少。官方没有公布，目前也没有看到第三方在真实流量上的统计。

## 🛠️ 对 Byron 自己 harness 的落地建议

1. **先查 stop reason，再解析。** JSON 输出只在 `end_turn` 时解析，工具调用只在 `tool_use` 时执行；流式要确认以 `message_stop` 结束，且没有停在打开的 `tool_use` block 上。把 `schema_enforcement_failed` 当成独立的失败类型，不要落到默认的 `"stop"`。
2. **服务层自己做 schema 校验。** 即使 stop reason 正常，也用 JSON Schema 校验器或 Pydantic / Zod 再验一遍，同时检查字符串长度这类 API 本来就不强制的约束。
3. **有限重试，失败后换路。** 官方说请求本身有效，重发可能成功，建议有限次数重试。连续失败时检查 prompt 和 schema 要的字段是否一致；如果源文本缺了必填值，重试没用，应把字段改成允许 `null`。再不行就降级到 5.5 或更早的模型，或者把分类、路由这类决策交给 Decision Model。注意 5.5 及以前的模型对 `enum` 大小写不保证一致，要做大小写不敏感比较。
4. **按入口分别处理。** Bedrock 要把那条 400 文案识别成可重试的 schema 失败；OpenAI 兼容层遇到 `length` 时，要区分是真截断还是 schema 对不上，不能一律加大 `max_tokens`；批量任务要逐条看 stop reason。
5. **预算和计费单独记账。** `max_tokens` 按预期输出的两倍左右设置，统计成本时把失败响应和批量里 `succeeded` 但 stop reason 失败的条目算进去，才能看出真实的每次成功成本。
6. **typed decision 和 LLM-as-judge 加失败分支。** 裁判输出解析失败时不能默认成某个选项，应记为无效并重试或转人工，否则失败会被静默算进某个标签。
7. **迁移前清理 schema。** 删掉 `nullable` 等非标准关键字，`additionalProperties` 设为 `false`，字段尽量都设为 required 并用 `null` 表示缺失，升级到认识新 stop reason 的 SDK。

## 🤔 我的判断

**定位：** 一次 API 契约层面的破坏性变更，影响的不是模型能力，而是下游对「结构化输出一定合法」的默认假设。

**亮点：**

- 失败有明确信号：直连 API 用新 stop reason 标出来，比静默返回坏 JSON 要好。
- 复杂度上限放宽，strict 工具从 20 个提到 256 个，`enum` 输出完全一致，对工具很多的 agent 是实际收益。
- 带 schema 的请求不会被别名或默认 fallback 悄悄换到新模型，老模型用户不会被动受影响。

**问题与局限：**

- 官方没有公布失败率，也没有解释放弃保证的原因。
- 失败在 Bedrock、OpenAI 兼容层、批量任务里表现各不相同，容易被误判。
- strict 工具调用对不上时可能只是少了调用，没有任何错误信号。
- Google Cloud、Foundry、OpenRouter 的失败表现没有查到专门说明。

**对工程的直接启发：** 把 API 层的 schema 约束从「硬契约」降级成「尽力而为」，在服务层补上 stop reason 检查、schema 校验、有限重试和失败记账，这套防线对任何模型都成立。

一句话：Claude 5.6 把结构化输出从保证变成了大多数时候成立，harness 要做的是把校验和失败处理拿回自己手里，并用真实流量测出失败率再决定是否迁移。

---

*觉得有启发的话，欢迎点赞、在看、转发。跟进最新 AI 前沿，关注我*
