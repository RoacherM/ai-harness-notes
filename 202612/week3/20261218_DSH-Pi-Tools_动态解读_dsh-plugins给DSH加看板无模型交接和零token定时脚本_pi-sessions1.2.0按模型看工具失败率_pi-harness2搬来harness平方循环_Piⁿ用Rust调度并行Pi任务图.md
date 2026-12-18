---
month: 202612
week: 3
date: 2026-12-18
type: 动态解读
slug: DSH-Pi-Tools
---

# DSH 和 Pi 的社区工具同一天冒出来四个：dsh-plugins 给 DSH 加看板、无模型调用的交接和零 token 定时脚本，pi-sessions 1.2.0 按模型看每个工具的失败率，pi-harness2 把 harness² 自适应循环搬进 Pi，Piⁿ 用 Rust 调度并行 Pi 任务图

你有没有过这种体验：同时开着好几个 coding agent 会话，侧边栏里一大堆历史会话，根本看不出哪个在跑、哪个在等你；一个会话上下文越滚越长，想换个新会话接着做，又不知道该怎么把要点带过去；月底看账单，只知道花了多少，不知道是哪个模型、哪个工具在浪费。12 月 17 日前后，DSH 和 Pi 的社区分别放出了几件针对这些痛点的工具。**问题是：它们各自解决哪一段，哪些会改动模型看到的上下文，哪些有安全和版本上的坑。**

这篇看的是 [@lukstei/dsh-plugins 用户指南](https://lukstei.com/dsh-plugins/)和它的 [GitHub 仓库](https://github.com/lukstei/dsh-plugins)、[HN Show HN](https://news.ycombinator.com/item?id=50943885)（抓取时 46 分、6 条评论）、[pi-sessions 1.2.0 的 Reddit 帖](https://www.reddit.com/r/PiCodingAgent/comments/1yn199g/update_pisessions_120_see_where_your_tokens_go/)和[仓库](https://github.com/psychobarge/pi-sessions)、pi-harness2 的 [Reddit 帖](https://www.reddit.com/r/PiCodingAgent/comments/1yn2bz5/i_built_a_native_pi_port_of_google_researchs/)和 [nsanta/pi-harness2 仓库](https://github.com/nsanta/pi-harness2)，以及 Piⁿ 的 [Pi 讨论帖](https://github.com/earendil-works/pi/discussions/13275)和[仓库](https://github.com/zhexusun10/Pi-n)。看完我的感受是：**这四个工具都不改模型，改的是会话管理、交接、观测和编排；其中最值得直接试的是 pi-sessions 的统计页和 dsh-plugins 的交接与定时脚本，pi-harness2 的探针会执行模型写的脚本，必须配沙箱。**

## 核心摘要

**@lukstei/dsh-plugins**（MIT，TypeScript，抓取时 8 星）是一组 DSH 插件。看板侧边栏只列出正在运行和在等你的会话，另有四列看板（To Do、Active、Review、Done）；会话工作区把一个会话放在左对齐、限宽的区域，文件、评审和相关会话叠在旁边；Git 评审可以不离开会话查看 agent 提交的 commit，并把代码行引用回给 agent；标签图标和桌面通知提示 agent 停下或在等批准。会话交接 `/handoff` 从会话日志生成一份简短的续接摘要，不调用模型，在新会话里继续，可以换模型，也可以在原生 DSH 会话和 ACP agent 会话之间交接；上下文变大时发送按钮旁会出现仪表，约 100k token 变黄，约 150k 变红。Sidecar 卡片显示每个会话的目标、当前请求、结果和下一步，由一个便宜模型维护，没配置 `model` 就不向任何地方发送。YAML 工作流用 `/wf` 按顺序执行多步提示，支持类型化参数、条件、零 token 的 `print` 步骤、子 agent 扇出和评审闸门，失败时停在该步并可重试，重启中断的运行会恢复为暂停。定时脚本按间隔在后台运行 TypeScript 脚本，安静时不调用模型，只有脚本返回提示时才唤醒 agent，最小间隔 60 秒，脚本在会话当前的沙箱策略下通过 harness 的 shell 工具运行。安装要求 DSH 和 Node 24.22.3 或 26.13.1 以上；插件版本号按 `<dsh-version>.<n>` 对应 DSH 版本，作者不支持跨 DSH 版本混用，而且包声明的 peer 范围是 `*`，安装时不会阻止版本不匹配。

**pi-sessions 1.2.0**（MIT，Python，32 星，发布于 2026-12-16 16:32 UTC，即北京时间 12 月 17 日 00:32）是浏览、预览、恢复和管理 Pi 会话的终端界面，基于 Marek Miśkiewicz 的 ccsessions 分支。1.2.0 新增统计页，按 `s` 打开：按天或按月看 token、未缓存 token、花费或模型回复数；按项目、模型或 token 类型拆分，可按时间段、项目、模型过滤；看每个工具在每个模型上的失败率；看输入中从缓存读取的比例；看按星期和小时的使用分布以及会话大小。它还修正了统计口径：token 和花费现在包含工具自己发起的模型调用，例如 `codemode` 脚本，和 Pi 自己的总计一致。

**pi-harness2**：Reddit 原帖正文已被删除，作者显示为 deleted，评论里有人指出帖子链接到的是 pi-elephant-goldfish 仓库。npm 上的 `pi-harness2` 0.1.0 在 2026-12-17 12:37 UTC（北京时间 20:37）发布，对应 [nsanta/pi-harness2](https://github.com/nsanta/pi-harness2)，所以下面按这个仓库写，但它是不是原帖作者的那个版本无法确认。它把 Google Research 的 harness² 方法做成 Pi 原生包，零运行时依赖，需要 Node 22 以上：提出候选的 harness 修改（通用和任务领域两个视角），在一次性工作区里对任务无界面地试跑，再把评审过的候选匿名合并成最终 harness，并把经验存进按任务区分的库。采纳结果是显式操作，采纳前会备份旧的 harness。

**Piⁿ**（MIT，Rust，2 星，12 月 17 日发布 v2.8.1）是本地优先的桌面工作台，内置 Pi 1.10.0 和私有的 Node.js 22.19.0，有 macOS 和 Windows 桌面版，Linux 提供本地浏览器版。Direct 模式是一个增强过的 Pi；Compile 模式由 Planner 写出自包含的任务，Rust 调度依赖图，并发 2 到 40 个 worker，每个节点都是完整能力的 Pi。默认启用五个插件：`pi-trim`、`pi-continuity`、`pi-goal-rail`、`pi-simple-timeout`、`pi-better-web-search`。

## 信息卡

- **@lukstei/dsh-plugins**：[lukstei.com/dsh-plugins](https://lukstei.com/dsh-plugins/)，[github.com/lukstei/dsh-plugins](https://github.com/lukstei/dsh-plugins)，[HN](https://news.ycombinator.com/item?id=50943885)
- **pi-sessions 1.2.0**：[github.com/psychobarge/pi-sessions](https://github.com/psychobarge/pi-sessions)，[Reddit](https://www.reddit.com/r/PiCodingAgent/comments/1yn199g/update_pisessions_120_see_where_your_tokens_go/)
- **pi-harness2**：[github.com/nsanta/pi-harness2](https://github.com/nsanta/pi-harness2)，[npm pi-harness2](https://www.npmjs.com/package/pi-harness2)，[Reddit（正文已删除）](https://www.reddit.com/r/PiCodingAgent/comments/1yn2bz5/i_built_a_native_pi_port_of_google_researchs/)
- **Piⁿ**：[github.com/zhexusun10/Pi-n](https://github.com/zhexusun10/Pi-n)，[Pi 讨论 #13275](https://github.com/earendil-works/pi/discussions/13275)
- **归档说明**：12 月 18 日全网热点聚合里 Byron 勾选的第 4 项，本仓库此前没有归档过

---

## 🎯 为什么这件事值得写

Pi 的设计是核心保持最小，DSH 也把大量能力交给插件。于是多会话管理、上下文交接、用量观测、并行编排这些日常问题，往往由社区插件补上。这四个工具正好覆盖了四段：看清哪些会话需要你、长会话怎么换新、钱和失败花在哪、多个 agent 怎么并行。它们的共同点是尽量不动模型上下文，这和你偏好的「把规则放进工具和运行时，而不是堆提示词」一致。

## 🏗️ 四个工具分别做什么

| 工具 | 平台 | 解决的问题 | 是否调用模型 | 主要注意点 |
| --- | --- | --- | --- | --- |
| dsh-plugins | DSH | 多会话看板、Git 评审、交接、YAML 工作流、定时脚本 | 交接不调用模型；Sidecar 用便宜模型 | 插件版本要和 DSH 版本对齐 |
| pi-sessions 1.2.0 | Pi | 会话浏览与用量、工具失败率、缓存占比统计 | 否 | 升级后首次启动会重读全部会话 |
| pi-harness2 | Pi | 自动提出、试跑、合并 harness 修改 | 是，每次运行都有真实模型调用 | 探针默认要求沙箱 |
| Piⁿ | Pi | 桌面工作台、并行 Pi 任务图、事件驱动的 Ambient Hook | 是 | Compile 的私有工作区不是凭证保险库 |

## 🧪 细节与数字

**dsh-plugins 的交接和压缩对比**

| | DSH 压缩 | 会话交接 |
| --- | --- | --- |
| 何时发生 | 接近模型上下文上限时自动压缩，也可 `/compact` | 到了检查点时运行 `/handoff` 或点仪表 |
| 在哪继续 | 同一个会话 | 新会话，同一模型或另选模型，可跨原生与 ACP |
| agent 拿到什么 | 模型总结较早的消息，保留哪些细节会变 | 插件从同一份会话日志生成同样的摘要，不调用模型 |
| 早期历史 | 原始消息保留在会话日志里 | 原会话一键可打开，新 agent 如果能访问原会话日志可以回查 |

交接后，新 agent 先读摘要，回复一段简短的 Goal、State、Next，然后等你确认。旧会话的输入框会被禁用，显示「Handed off, continue in the new session」。父会话最后一条 agent 消息会以只读卡片显示在新会话顶部，不会发给模型。

**pi-harness2 的安全和局限**

- 探针默认拒绝运行，除非配置了 `H2_PROBE_SANDBOX`，或者显式设置 `H2_ALLOW_UNSANDBOXED_PROBES=1`。原因是探针会用 `--approve` 运行模型写的脚本。内置的 `auto` 选项使用 bubblewrap：宿主机根目录只读，工作区可写，无网络。
- 子进程环境变量走白名单，只保留安全的 shell 变量和所选模型的提供方凭证，其他宿主机密钥会被丢掉。
- 安全相关开关只从环境变量读取，不从仓库里的 `config.json` 读取；仓库配置只能指定 PATH 上的裸 `piBin` 名称。
- 模型默认不能自己触发运行，只有设置 `H2_ALLOW_MODEL_RUNS=1` 才能调用 `h2_run`。
- `H2_MAX_COST_USD` 限制每次运行的花费，12 月 16 日的提交加了探针前预留 `H2_PROBE_COST_ESTIMATE_USD`（默认 1 美元），防止并发探针超出上限。
- 作者列出的局限：子 agent 部分只是占位说明；候选扩展在探针时不会加载，因为探针用 `--no-extensions` 运行，所以扩展类改动只会被提出，不会被测量；没有基准适配器，评审是 LLM 按评分细则打分，是带证据的意见，不是测量。

**Piⁿ 的几个数字和设计**

- README 称同一个仓库、同一个 GPT-6 Luna（max）、新会话里发一句 `Hi`，第一次回复后的上下文在 Piⁿ Direct 里是 1.17k token，在 Codex 里是 18k。这是作者自己的测量。
- `pi-trim` 的 aggressive 模式把 Pi 1.9.0 默认系统文本从 459 token 减到 124 token，减少 73.0%，保留工具 schema、规则和用户指令。
- `pi-simple-timeout` 给前台 `bash` 默认 120 秒超时，作者引用 Li 等人的论文说有 34 次 Pi 运行卡在最后一条 shell 命令直到任务超时。
- `pi-goal-rail` 的 `/goal` 在 agent 第一次声称完成后，会让它重新检查原始要求，默认连续两次确认或六轮后停止。
- Compile 默认最多三个节点共享源目录；四个以上节点同时就绪时，会等待正在写源目录的节点结束，然后拍快照，在独立工作区里运行。macOS 用 Seatbelt，Linux 用 bubblewrap。文档明确说 Windows 没有按节点的文件系统沙箱，私有工作区不是凭证保险库。
- Compile 的 Git 快照会收集项目文件，即使它们匹配 `.gitignore`，文档提醒 `.gitignore` 不是密钥或产物过滤器。
- 每个节点拿到自己的任务和项目文件，普通依赖只传递上游工作区的结果，不传递上游 agent 的指令或对话。
- 实验性的 Ambient Hook 让脚本在后台监听事件，监听和过滤不调用模型，后端按事件 ID 去重，只有过滤后的消息才会交给 Direct 或 Compile 会话。

## 🔬 社区反馈

HN 上对 dsh-plugins 的评论不多。有人分享自己离不开的三个自定义插件（提示音、字体缩放、折叠改动文件列表），有人提到自己的 Pi 工具仓库 github.com/comalice/pi-tools，工作流用 TypeScript 写；有人用 Forgejo 做 DSH 工作流里的看板；也有人认为这套插件是为一个人和他的流程定制的，「对我有用」和「对你有用」之间有差距。pi-sessions 的 Reddit 帖有 42 分，没有评论。Piⁿ 的讨论帖没有回复。

## 🧭 对 Byron：DSH、Pi、Herdr、可观测性

1. **先装 pi-sessions 1.2.0 看统计页。** 你同时用中转站的多个模型和 Pi，按模型看每个工具的失败率和缓存读取比例，能直接发现哪个模型在某类工具上老出错，或者哪类会话缓存命中低。它只读本地会话文件，不调用模型。注意它读的是 Pi 的会话目录，如果 Pi 在容器里或会话目录被改过，要用 `PI_SESSIONS_ROOT` 指过去。
2. **DSH 用户可以试交接和定时脚本。** `/handoff` 不调用模型生成摘要，适合在子任务结束时换新会话，也适合从原生 DSH 会话切到 ACP agent 会话。定时脚本安静时不花 token，适合「每 5 分钟看一次 CI，失败才叫我」这类需求。Sidecar 会调用你配置的便宜模型，要算进成本。
3. **装 dsh-plugins 前先对版本。** 插件版本号前缀对应 DSH 版本，安装命令不会阻止不匹配，出问题时用 `@lukstei/<package>@<dsh-version>.<n>` 固定。
4. **pi-harness2 只在沙箱里试。** 它会在一次性工作区运行模型写的脚本，默认要求沙箱，box 是 Linux，可以用内置的 bubblewrap 配置。它的评审是 LLM 打分，不是基准测量，结果要自己复核；扩展类改动不会在探针里被测量。可以把它当作 harness 自适应实验的脚手架，不要直接采纳它给出的 harness。
5. **Piⁿ 和 Herdr 的定位不同。** 你日常用 Herdr 驱动多个 agent，Piⁿ 是围绕 Pi 的桌面工作台，Compile 模式用 Rust 调度并行 Pi。可以借鉴的是它的两个做法：节点之间只传文件和验收标准，不传对话；监听和过滤事件不调用模型。Compile 快照会包含 `.gitignore` 里的文件，拿真实项目试之前先确认没有密钥被复制进私有工作区。
6. **这些都是小众新项目。** 星数在 2 到 32 之间，迭代快，适合读设计和小范围试用，不适合直接放进日常主流程。

## 🤔 我的判断

**定位：** 四个社区工程样本，分别补 DSH 和 Pi 在会话管理、交接、观测和编排上的空缺。

**亮点：**

- dsh-plugins 的交接不调用模型，摘要可复现，还能跨原生和 ACP 会话。
- 定时脚本把轮询交给脚本，只有需要时才唤醒模型。
- pi-sessions 把工具失败率和缓存占比按模型拆开，并修正了工具内部模型调用的统计口径。
- pi-harness2 的沙箱默认拒绝、环境变量白名单、花费上限做得比较认真。
- Piⁿ 把超时、续写恢复、目标复核这些运行时问题做成默认插件。

**问题与局限：**

- pi-harness2 的 Reddit 原帖已删除，无法确认原帖对应哪个仓库。
- dsh-plugins 和 DSH 版本强绑定，升级要同步。
- pi-harness2 没有基准适配器，评审依赖 LLM。
- Piⁿ 的上下文对比是作者自测，Compile 在 Windows 上没有按节点沙箱。
- 四个项目用户量都小，缺少第三方使用反馈。

**对工程的直接启发：**

1. 会话交接可以做成确定性的日志摘要，不必每次让模型总结。
2. 后台轮询交给脚本，模型只在事件发生时被唤醒。
3. 可观测性至少要按模型拆开工具失败率和缓存占比。
4. 自动改 harness 的工具必须默认沙箱，并且评审结果要能复核。

一句话：这四个工具的价值不在模型能力，而在把会话、交接、花费和并行编排变得可见、可控，其中 pi-sessions 的统计页和 dsh-plugins 的无模型交接最值得先试。

---

*觉得有启发的话，欢迎点赞、在看、转发。跟进最新 AI 前沿，关注我*
