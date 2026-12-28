---
month: 202612
week: 4
date: 2026-12-28
type: 动态解读
slug: Codex-ModelRouting
---

# 没修好，那条「修复」帖是反讽：Codex 选旗舰模型却被静默路由到 gpt-5.6-luna 的报告，从 12 月 18 日一直延续到 12 月 28 日，官方 changelog、状态页和 Tibo 都没有说过修复，客服在个案里承认后台记录的模型标签和用户所选不同，但没说实际是哪个模型

12 月 27 日的跨平台简报里有一条「Codex 选模型据称终于生效了」，来源是 @buildwithhassan 12 月 25 日凌晨（台北时间）的帖子「OpenAI finally fixed Codex. Now you always get the model you pick.」。背景是 @wladefant 12 月 23 日转述的 GitHub issue：一位每月 100 美元的 ChatGPT Pro 用户，在 Codex 里选 GPT-6.3 Astra、6.2 Astra、6.2 Sol、6.1 Sol，后台实际都由 gpt-5.6-luna 服务，额度却按旗舰扣。Byron 自己 12 月 21 日也在 X 上 @ 了 OpenAI 的几位负责人，说 Pro 账号在 Codex CLI 0.179.0 里被从 gpt-6.3-astra 静默路由到一个不支持音频的旧模型，而 `response.created` 仍然回显 `"model": "gpt-6.3-astra"`。**问题是：到底修没修，证据在哪，还有什么没确认，以及自己怎么验证每次请求实际是哪个模型在答。**

这篇核对了两条原始帖子及其配图和回复、Byron 自己的相关帖子、Tibo（@thsottiaux）12 月 20 日以来的帖子、openai/codex 仓库里十几条相关 issue 及其评论、Codex 官方 changelog、openai/codex 的 release 列表、OpenAI 状态页历史、两篇 OpenAI 帮助中心文档、HN 讨论和一篇第三方报道，并读了 openai/codex 当前 main 分支（8eb11e4）里处理服务端模型标识的源码。Reddit 返回 403，没能直接读。看完我的感受是：**「修复」这个说法站不住，它来自一条反讽帖；但「确实被换成了 Luna」也还没有被官方证实，目前最硬的证据是客服的书面回复和大量相互独立的行为指纹测试，两者都还差服务端日志这一步。**

## 核心摘要

那条「修复」帖是反讽。帖子配图是 Codex 的「Select model」菜单，Default 下面四项全写着 GPT-5.6 Luna，其中一项打了勾，旁边「Older models」展开的子菜单里七项也全是 GPT-5.6 Luna，顶部状态栏显示「5.6 Luna Extra High」。回复区基本都按玩笑理解，有人写「A model picker with the same model repeated 12 times is technically still a choice.」，也有人直接说这张图是在讽刺。帖子发布于 2026-12-24 21:37 UTC，即台北时间 12 月 25 日 05:37，抓取时 1,547 赞、37 条回复。

问题本身没有消失的迹象。openai/codex 上最早的集中报告是 [#69123](https://github.com/openai/codex/issues/69123)（12 月 18 日），之后有 [#70228](https://github.com/openai/codex/issues/70228)（也就是 wladefant 转述的那条）。「修复」帖之后新开的同类 issue 包括 [#70670](https://github.com/openai/codex/issues/70670)（12 月 25 日）、[#70736](https://github.com/openai/codex/issues/70736)（12 月 25 日）、[#71029](https://github.com/openai/codex/issues/71029)（12 月 27 日）、[#71233](https://github.com/openai/codex/issues/71233) 和 [#71282](https://github.com/openai/codex/issues/71282)（都在 12 月 27 日，台北时间 12 月 28 日），这些 issue 截至本文写作时全部是 open，没有 OpenAI 成员回复。

官方渠道没有修复说明。Codex changelog 最新一条是 12 月 23 日的 CLI 0.180.0，内容里没有模型路由相关的修复；状态页 12 月的事故记录里没有模型路由相关条目；Tibo 这几天的帖子主要是节日额度重置，唯一和模型能力有关的一句是 12 月 21 日回复「You nerfed 6.3astra don't you?」时说的「Model reasoning efforts or capabilities are not changed post-launch.」，没有提到路由。

也有少数账号报告恢复。#69123 里一位用户说 12 月 22 日测出多个模型都指向 gpt-5.6-luna，12 月 24 日 09:32（UTC+8）复测时 6.3 Astra 和 6.2 Sol 的指纹恢复正常；另一位用户说账号静置一段时间后指纹也恢复了。这说明现象可能是按账号、按时段变化的，不能据此说整体修好了。

## 信息卡

- **事件**：Codex 订阅用户所选模型被静默路由到 gpt-5.6-luna，以及一条被误读为「已修复」的反讽帖
- **涉及方**：OpenAI Codex（ChatGPT 订阅登录）
- **时间线（台北时间）**：12 月 18 日 #69123 开启；12 月 21 日 21:19 Byron 发帖反映；12 月 23 日 14:27 wladefant 转述 #70228；12 月 25 日 05:37 buildwithhassan 发反讽帖；12 月 25 日到 28 日持续有新 issue
- **原始帖子**：[wladefant 转述](https://x.com/wladefant/status/2135623311262359900) · [buildwithhassan 反讽帖](https://x.com/buildwithhassan/status/2136214700824146066) · [Byron 12 月 21 日的帖子](https://x.com/ByronVon1/status/2135002273273233820)
- **官方渠道**：[Codex changelog](https://learn.chatgpt.com/docs/changelog) · [OpenAI 状态页历史](https://status.openai.com/history) · [Luna Reserve 说明](https://help.openai.com/articles/20001499-luna-reserve-in-codex-and-chatgpt-work) · [Using Codex with your ChatGPT plan](https://help.openai.com/en/articles/11369540-using-codex-with-your-chatgpt-plan)
- **讨论**：[HN 51016225](https://news.ycombinator.com/item?id=51016225) · [Tech City Authority 12 月 21 日报道](https://www.techcityauthority.com/2026/12/codex-users-say-gpt-6-3-astra-requests-routed-gpt-5-6-luna.html)
- **归档说明**：12 月 27 日跨平台简报里 Byron 勾选的一项，本仓库此前没有这篇的笔记

## 🎯 为什么这件事值得写

对同时跑多个 harness 的人来说，「我选的模型就是实际回答的模型」是所有评测、交叉 review 和成本核算的前提。如果订阅通道会在不告知的情况下换模型，那么同一套提示词、同一个 harness 在不同日期跑出来的结果就不能直接比较，按模型统计的额度消耗也会失真。

这件事还有一个信息传播上的教训：一条反讽帖被当成了修复公告。判断这类消息，要看配图和官方渠道，而不是只看标题文字。

## 🧾 证据逐条核对

### 1. 「修复」帖：反讽

| 项目 | 观察 |
| --- | --- |
| 文字 | 「OpenAI finally fixed Codex. Now you always get the model you pick.」 |
| 配图 | 选择器里每一项都是 GPT-5.6 Luna，顶部显示「5.6 Luna Extra High」 |
| 回复 | 多数是玩笑或抱怨仍被路由到 Luna，例如「Yes it route to luna silently.」「我的两个pro200刀账号 一直被路由到5.6luna」 |
| 作者其他帖子 | 同一天还发了「Google finally fixed resets. You get a free one today... OpenAI, this is how you do it.」，语气同样是调侃，但这只能作为旁证 |

结论：这条帖子不能当作修复证据。

### 2. 原始 bug 报告：#70228

issue 标题写明是 Pro 100 美元账号，支持工单号 23957132。报告人称在 Windows 和 macOS 的 Codex 桌面端，所选的四个旗舰模型都被 gpt-5.6-luna 服务，界面仍显示所选模型，额度按旗舰扣。证据包括：Settings 里 Usage 的 By model 出现了从未选过的 gpt-5.6-luna；周额度还剩约 86%，所以不是额度用完后的 Luna Reserve；客服书面确认「Usage > By model reflects the models actually used」，并确认 Luna Reserve 只在常规用量耗尽后生效；客服承认看到了截图和反馈 ID，但不确认路由变化，表示无法重置用量，按比例退款「undecided」。登出、换网络、换设备都无效，报告人因此判断是账号侧的问题。

### 3. 「修复」帖之后的新报告

| Issue | 开启时间（台北时间） | 要点 |
| --- | --- | --- |
| [#70670](https://github.com/openai/codex/issues/70670) | 12 月 25 日 12:34 | Pro 200 美元，选 GPT-6.3 Astra Max，ModelTrace 指纹 98.6% 指向 gpt-5.6-luna，gpt-6.3-astra 为 0.0%；7 天用量里 91.2% 记在 gpt-6.3-astra，未列出 gpt-5.6-luna |
| [#70736](https://github.com/openai/codex/issues/70736) | 12 月 25 日 22:26 | Pro，7 轮 21 个样本，Dubias 指纹全部指向 gpt-5.6-luna，置信度 99.06% 到 99.99%；12 月 25 日 17:45（UTC+8）重新登录并等待约 19 小时后复测仍是 99.952% |
| [#71029](https://github.com/openai/codex/issues/71029) | 12 月 27 日 10:50 | prolite，9 个可见模型、全部推理档位、fast 和 default 两档共 106 组，ModelTrace 106/106 指向 gpt-5.6-luna；WebSocket `response.completed.model` 在 106/106 组里都回显请求的模型名 |
| [#71282](https://github.com/openai/codex/issues/71282) | 12 月 28 日 07:44 | Pro 200，称从 12 月 27 日约 05:00 PST 起 6.3 Astra 质量明显下降，Dubias 和 ModelTrace 都指向 gpt-5.6-luna，糖果题多数回答 29（预期 21） |
| [#71233](https://github.com/openai/codex/issues/71233) | 12 月 28 日 02:01 | 内容主要是辱骂，12 月 28 日有一句「Today 5.6 luna again」 |

#70736 的作者后来在 [#70736 的更正](https://github.com/openai/codex/issues/70736)里说明，之前标注为「美国出口」的两轮其实仍走东京 VPN，因为 Windows 上的 Codex CLI 忽略了代理环境变量；改走系统代理并在 TCP 层确认走美国出口后，结果仍是 gpt-5.6-luna 99.9834%。

### 4. 客服的书面回复

#70670 里一位用户 12 月 27 日贴出客服回复。他说 12 月 26 日用 Pro 账号直接向 Codex 后端发了四个测试请求（gpt-6.3-astra、gpt-6.2-astra、gpt-6.2-sol，以及作为对照的 gpt-5.6-luna），每个响应里的模型名都是请求的名字；他把四个 `x-oai-request-id` 交给客服，客服回复：

> For the three Astra and Sol requests, the records I could check showed a model label that differed from the one you reported selecting. That difference does not establish which model generated each response or why the names differed.

也就是说，OpenAI 自己的记录里，三个旗舰请求的模型标签和用户所选不同，响应却仍返回所选的名字；但客服没有说另一个标签是什么，也说这不能确定实际由哪个模型生成。这是目前最接近服务端证据的一条，但它是用户转述的客服回复，我没有看到原始截图以外的佐证，原始请求 ID 也被作者隐去了。

另外，#69748 的评论里有人转述，客服 12 月 22 日书面表示，即使订阅有效，模型和功能访问也可能根据账号活动被临时限制。#70670 的作者说，12 月 26 日客服的 AI 支持回复称「Model access can be temporarily limited even on Pro」。这两条都指向「账号级限制」这种可能解释，但都没有说明限制具体表现为换成哪个模型。

### 5. 反例和干扰因素

- **有账号复现不出来。** #69123 里一位 Pro Lite 用户 12 月 20 日说，gpt-6.3-astra 从 low 到 max 的 21 个回复里 Dubias 一次都没判成 Luna，音频探测也被 6.3 接受。
- **有账号后来恢复。** 见核心摘要。
- **后台调用会污染统计。** 帮助中心写明，用 ChatGPT 账号登录时 auto-review 安全检查免费、不计入用量。#70228 的评论里有人统计本地历史，12 月 17 日到 23 日有 192 个用户轮次和 582 个自动安全审查轮次，并在响应头里看到 `x-codex-safety-buffering-faster-model: gpt-6-luna`。#69875 里有人把 Messages 里 54 条 gpt-6-luna 和桌面日志里 54 个 `thread_summary`、`thread_title`、`thread_description` 事件对上，推测 Messages 图会把后台调用算进去。#69815 的评论里也有人在本地日志里看到 gpt-6-luna 的 safety-buffering 头和标为 gpt-5.6-luna 的 Guardian 记录。所以用量页里出现 Luna，不一定说明主回复被换了模型。
- **指纹工具不是服务端日志。** 报告人自己也多处说明指纹只是行为证据。

## 💰 额度和补偿

没有查到任何面向受影响用户的额度补偿或退款安排。个案里，#70228 的客服表示无法重置用量，退款「undecided」；#69748 评论里的个案被拒绝退款或补偿；#70670 的作者说客服拒绝了 10 天订阅延期。Tibo 这几天宣布了多次节日额度重置，但这些是面向用户的普遍重置，没有任何一条说明和路由问题有关，不能算作补偿。

## 🔍 怎么确认实际是哪个模型在答

按可靠性从高到低排：

1. **请求 ID 加客服查询。** 保存每个请求的 `x-oai-request-id`，交给客服问后台记录的模型标签。这是唯一能触达服务端记录的途径，但上面的个案显示客服可能不透露具体标签。
2. **`openai-model` 响应头。** Codex 源码里，SSE 和 WebSocket 响应如果带 `openai-model` 头，会被当作服务端实际模型（`ServerModel`）；和请求的模型不一致时，客户端记录警告并发出 `ModelReroute` 事件。但源码注释说这个头用于「backend safety routing」，而且当前警告文案写的是因高风险网络活动被路由到 gpt-5.2，是旧的网络安全降级场景。社区报告里，#71029 说 `response.completed.model` 一直回显请求的模型，#69815 的评论说两条响应里没有 `openai-model` 头。所以这个头缺失时什么也证明不了，出现且不一致时才是强信号。另外，`ModelReroute` 事件在 rollout 持久化策略里被丢弃，事后翻会话文件看不到它。
3. **能力探测。** 社区常用的有三种：发一段短音频，6.3 Astra 能接受而 Luna 会返回「Audio input is not supported by this model」；糖果题，社区帖子称答 21 是正常、答 29 多为被换（这是社区说法，未经验证）；行为指纹工具 Dubias（`lmfpd`）和 ModelTrace。
4. **推理 token 占比。** 本地 `~/.codex/sessions/YYYY/MM/DD/rollout-*.jsonl` 里的 `token_count` 事件带 `reasoning_output_tokens` 和 `output_tokens`。多条报告显示被怀疑降级的轮次推理占比骤降，甚至为 0。这只能作为旁证。
5. **用量页。** Usage history 的 By model 和 Messages 的 By model 是两个不同的统计，社区报告里两者经常对不上，而且 Messages 可能包含后台调用。可以用来发现异常，不能单独定论。

本地会话文件本身不能证明服务端模型：`turn_context` 里的 `model` 是客户端请求的模型，多位报告人都确认本地记录一直写着所选模型。

## 🛠️ 对 Byron 自己 harness 的落地建议

目标是把「实际服务模型」从不可见变成每轮都有记录、异常时能拦住的信号。

1. **Codex：每轮记录四个字段。** 请求的模型、响应里回显的模型、`openai-model` 头（有或无、值是什么）、`x-oai-request-id`，再加上 `reasoning_output_tokens / output_tokens`。可以用本地代理记录响应头，或者在跑 `codex exec --json` 时保存输出事件。`openai-model` 头存在且和请求不一致时直接判为异常。
2. **Codex：每天跑一次固定探针。** 用同一段短音频和同一道有确定答案的题，分别请求 gpt-6.3-astra 和显式的 gpt-5.6-luna 作为对照。旗舰请求的结果如果和 Luna 对照组一致、和自己前几天的基线不一致，就标记为可疑。探针结果连同请求 ID 存档，方便事后找客服核对。
3. **Codex：不要只看用量页。** 对比 Usage history 和 Messages 两个 By model 视图，并把 auto-review、标题、摘要这类后台调用考虑进去。只有在用量页、探针和推理占比三个信号同时异常时，才当作路由问题处理。
4. **Pi：区分订阅通道和 API 通道。** 如果 Pi 通过 ChatGPT 订阅接入 Codex 后端，它面对的是同一个服务端，上面的检查同样适用；如果走 API key，响应里的模型字段是否可信需要单独验证，本文没有验证这一点。Pi 的会话文件记录的是客户端选择的 provider 和 model，同样只能说明请求了什么。
5. **Herdr：把检查放在启动参数和结果闸门上。** Herdr 负责调度各个 agent，本身不决定模型。可以在每个 pane 启动 agent 时固定模型参数，并在任务结束时跑一个检查脚本，读取上面记录的字段和探针结果；发现可疑就暂停后续步骤，把请求 ID 和会话 ID 写进报告，而不是让后续流程继续用可能被换掉的模型产出。
6. **交叉 review 不要只依赖同一家的订阅通道。** 如果用另一个模型做 review 来兜底，review 模型最好走不同的通道或供应商，否则两个环节可能同时受同一个账号级路由影响。

## 🤔 我的判断

**定位：** 一次尚未被官方确认、也没有证据表明已修复的订阅侧模型路由争议，外加一次把反讽帖误读成修复公告的传播失误。

**已确认：**

- 「OpenAI finally fixed Codex」帖子的配图里，模型选择器每一项都是 GPT-5.6 Luna，是反讽。
- 12 月 25 日到 28 日仍有多个新 issue 报告所选模型被路由到 gpt-5.6-luna，相关 issue 都还开着。
- 官方 changelog、状态页和 Tibo 的公开帖子里没有修复说明。
- 响应和本地日志里的模型名会回显请求的模型，不能用来证明实际服务模型。

**待确认：**

- 实际服务的到底是不是 gpt-5.6-luna。指纹、能力探测和推理占比都是行为证据，客服只承认后台标签不同，没说是什么标签。
- 如果存在路由，原因是什么：容量、账号级限制、安全策略，还是统计口径问题。
- 受影响范围有多大。有账号复现不出来，也有账号后来恢复。
- 是否会有额度补偿或退款。目前只看到个案被拒或悬而未决。

**对工程的直接启发：** 把「请求的模型」和「服务的模型」当成两个字段分别记录，用固定探针和对照组做日常校验，异常时保留请求 ID。这样即使供应商不披露路由，自己也能发现并拦住。

一句话：Codex 选模型没有证据表明已经修好，那条帖子是反讽；问题是否真实存在、原因是什么仍待官方说明，在那之前只能靠响应头、固定探针和请求 ID 自己验证。

---

*觉得有启发的话，欢迎点赞、在看、转发。跟进最新 AI 前沿，关注我*
