---
month: 202612
week: 1
date: 2026-12-03
type: 论文解读
slug: Freehand
---

# 主流 harness 给前沿模型做的决定会变成笼子：Freehand 在 11 个设置里都赢过官方 harness，平均高 5.1 分、成本低 49%，弱模型上官方又赢回去

你有没有过这种体验：换了一个更强的模型，编码 agent 却还是按同一套流程走，同一组超时，到了上下文阈值就自动摘要。行业里这叫 first-party harness，Codex、Claude Code、Gemini CLI 都是模型厂给自己旗舰模型配的运行时。**问题是：这些在任务开始前就替模型做掉的决定，到了前沿模型身上，还是在帮它，还是已经开始挡住它？**

这篇工作来自 Microsoft 组织下发布的仓库，作者还包括西安交通大学的 Jihua Zhu。它把 Sutton 的 Bitter Lesson 搬到 agent harness 上，并给出一个极简运行时 Freehand：只给模型一个 shell、一份可编辑的记忆，和一只计费表，其余全部留给模型自己决定。看完我的感受是：**最有杀伤力的不是「工具越少越好」，而是同一套官方预设在弱模型上是拐杖、在前沿模型上变成笼子，而且这个翻转被直接测出来了。**

## 核心摘要

作者先审计了八个常用 harness 的源码和抓到的 API 请求，把任务执行上的干预分成三轴：A1 任务策略（系统提示和运行中提醒规定怎么做），A2 动作与观察接口（固定工具集和超时），A3 阈值驱动的上下文管理（到达窗口比例就自动摘要）。Codex 的静态前缀大约 15.1K、默认 23 个工具、90% 窗口触发自动摘要；Claude Code 大约 8.5K 和 22 个工具；Gemini CLI 大约 9.5K，并规定 Research → Strategy → Execution；就连偏轻的 Pi 也有大约 1.2K 前缀、4 个文件工具和靠近窗口上限的自动摘要。Freehand 把这三轴都交还模型：约 200 词的提示只描述运行时、不规定流程，唯一的工具是 `bash(command, timeout_s?)`，对话历史以提供方原生消息格式放在环境里的 `transcript.json`，模型用同一个 shell 修剪、压缩、插入截图；每轮结束后附一行状态，汇报轮次、上下文大小、累计 token、费用和已用时间，但不告诉模型该怎么处理。评测覆盖五个域、三个前沿模型家族、共 11 个设置：GPT-6-astra 与 Claude Opus 5.5 跑满 Terminal-Bench 4（63 题、5 轮）、Terminal-Bench Science（70 题、3 轮）、Agents' Last Exam（105 题、3 轮）、OSWorld 2.1（108 题、3 轮）和 AutomationBench（600 题、2 轮），Gemini 4 Carbon 只跑 Terminal-Bench 4，全部 high reasoning effort，191 轮评测。Freehand 在全部 11 个设置上同时拿到最高官方分和最低单任务成本，相对各模型官方 harness 平均高 5.1 个点、成本低 49%（10 个 GPT/Claude 设置上均分 63.2% 对 58.4%，每任务 3.23 美元对 6.70 美元）；也全面超过 OpenCode、Pi、DeepSeek Harness，以及同样只给 bash 却仍固定六步清单和 30 秒超时的 mini-swe-agent（Terminal-Bench 4 上 57.1% 对 53.7%，成本低 26%）。对照消融表明，去掉模型侧的上下文自管理后准确率几乎不动、成本上升 7% 到 19%；把 Codex 的提示和工具接回 Freehand 的循环，ALE 上掉 3.8 个点、成本升 68%，Terminal-Bench 4 上掉 2.5 个点、成本升 53%。同一套官方 harness 在更弱的同家族模型上又赢回去：Codex 在 GPT-6 Sol 上领先 5.7 个点，Claude Code 在 Claude Sonnet 5.5 上领先 6.7 个点，DeepSeek Harness 在 DeepSeek V4.1 Flash 上领先 5.1 个点。这篇的价值定位是：**把「harness 该替模型决定多少」从口味之争变成可翻转的实证，并给出一个把策略、超时和记忆杠杆一并交还模型的最小运行时。**

## 论文信息

- **标题**：Freehand: The Bitter Lesson Comes to Agent Harnesses
- **作者**：Zezi Zeng、Yuke Zhao、Muzhao Tian、Yifan Yang、Qi Dai、Bei Liu、Kai Qiu、Bohan Zhuang、Jihua Zhu、Chong Luo
- **机构**：代码以 Microsoft 组织仓库发布；作者信息中可见西安交通大学（Jihua Zhu，zhujh@xjtu.edu.cn）
- **仓库**：https://github.com/microsoft/FreeHand
- **链接**：https://arxiv.org/abs/2612.02442（2026-12-01 提交，cs.AI，2026-12-02 进入 arXiv 新稿并交叉到 cs.SE；同日进入 Hugging Face Daily Papers）。许可证为 arXiv.org perpetual non-exclusive license

---

## 🎯 为什么这件事值得写

主流 harness 越做越重，不是因为没人怀疑过预设，而是这些预设曾经对弱模型非常值钱：固定超时能把卡在交互提示符上的 agent 救出来，只读后编辑、工具优先级、到阈值就压缩，都能减少明显的失误。作者的判断是，一个预设值不值，取决于它防止的错误是否还多过它挡住的正确调整。模型越会利用任务中途出现的报错、测试结果和耗时估计，这个天平就会翻过去，而预设仍然在每一轮收取 token 和回合的开销。

这件事正好对着我们一直在看的 harness 设计：Pi、官方 CLI、以及各种「再加一层工作流和中间件」的进化路线。作者在相关工作里明确说，现有 harness 工程和自动进化大多还在往模型外面叠控制，他们问的是相反的问题：**当前沿模型同时拿掉策略处方、专用工具和阈值压缩时，会发生什么？** 删除预设还不够，模型还得拿到做这些决定的杠杆：自己定超时、自己改历史、并能看见已经花了多少钱。

## 🏗️ 机制：一只壳、一份记忆、一只表

**A1，描述性提示。** 大约 200 词，只说明循环怎么转、有什么接口、状态栏里有哪些数字，并写明「除此之外没有替你决定任何事」。没有编码规范，没有运行中提醒。

**A2，唯一的 bash。** 模型自己设 `timeout_s`，可以直接调系统工具和库，也可以当场写脚本。不调工具就干净结束循环。作者强调这不是「工具越少越好」：mini-swe-agent 同样只暴露 bash，却仍用六步 SWE 清单和写死的 30 秒超时，所以对照的是「把控制权交还」，而不是接口的外表。

**A3，记忆是环境里的文件。** 活跃对话历史是可改的 `transcript.json`，格式就是提供方原生 schema，所以模型可以用 bash 把截图做成 base64，写成原生 image block，下一轮直接看，用完再剪掉，不必再配一个视觉工具。每轮一行状态：轮次、上下文大小、累计 token 与费用、已用时间。短轨迹可以完全不管记忆，长轨迹则在子任务边界上修剪。

评测里所有 harness 钉在评测时的默认版本，相同容器或官方验证器。OSWorld 2.1 上，Codex、Claude Code、OpenCode、Pi 和 DeepSeek Harness 都接了官方默认的桌面 GUI MCP，Freehand 故意不用任何域专用 MCP，五个基准都只走 bash。钉住的版本包括 Codex 0.153.2 到 0.162.1、Claude Code 2.1.170 或 2.1.299、Gemini CLI 0.66.0、OpenCode 1.19.0、Pi 0.87.1 或 1.5.2、DeepSeek Harness 0.2.2rc2、mini-swe-agent 2.4.6。费用按统一标价，时间做了跨机器和 API 漂移的净运行时归一化，并另做同机、同 API、同时窗的五路 lockstep 复核。

## 🧪 关键证据或主结果

主表（论文 Table 2）里，11 个设置全部是 Freehand 分最高、成本最低。相对官方 harness，最大分差出现在 OSWorld 2.1 的 Astra（76.2% 对 Codex 的 68.3%，+7.9）和 Terminal-Bench 4 的 Carbon（57.1% 对 Gemini CLI 的 49.5%，+7.6）以及 Opus（61.9% 对 Claude Code 的 54.9%，+7.0）。GUI 任务上这一点特别刺眼：Freehand 没有桌面 MCP，却在 OSWorld 2.1 上把 Astra 做到 76.2%、3.96 美元、12.0 分钟，把 Opus 做到 80.1%、2.09 美元、15.5 分钟，大约是官方成本的四分之一、时间的一半。十个 GPT/Claude 设置的均分是 Freehand 63.2%，Pi 59.3%，官方 58.4%，DeepSeek Harness 57.4%，OpenCode 56.8%；均成本分别是 3.23、4.49、6.70、12.76 和 5.16 美元。相对 Pi，Terminal-Bench 4 上 Astra 高 6.0 个点、Opus 高 4.8 个点，成本低 20% 到 35%，十个设置平均成本低 28%。相对 DeepSeek Harness 平均高 5.8 个点、成本低 75%，其中 Terminal-Bench Science 的 Astra 是 63.8% 对 52.9%，7.71 美元对 56.56 美元。任务级配对置换检验和两层聚类自助法给出的总分和总成本优势都是 $p<0.001$。

成本从哪来。相对官方 harness，累计输入 token 在 11 个设置上下降 44% 到 91%：OSWorld 2.1 的 Astra 从 12.66M 降到 1.11M（-91%），ALE 的 Astra 从 2.70M 降到 0.59M（-78%）。静态前缀本身就从 5.2K 到 15.1K 收到大约 0.35K。短任务上几乎不用改历史：AutomationBench 大约 14 轮，99.8% 的任务零次上下文编辑，仍然靠更瘦的回合把 token 砍掉 51% 到 67%，并在两个模型上分别涨 4.7 和 6.5 个点。长任务上自管理才明显省钱，例如 TB-Science 的 Opus 把累计输入从 24.54M 压到 8.92M（-64%）。

对照消融在同一套 Freehand 循环里做。去掉自管理、改回 90% 阈值自动压缩，ALE 上 67.7%±1.0 对 67.5%±0.4，Terminal-Bench 4 上 56.8%±2.1 对 57.1%±3.0，准确率统计上没有变化，但每任务成本分别升 19% 和 7%。接回 Codex 提示和工具后，准确率下降、成本明显上升。这说明分的来源主要是策略和执行自由，自管理更多是在长程上继续省钱。

弱模型翻转是假设的直接检验。同一套 Terminal-Bench 4、各 5 轮：GPT-6 Sol 上 Codex 34.9% 对 Freehand 29.2%；Claude Sonnet 5.5 上 Claude Code 41.6% 对 34.9%；DeepSeek V4.1 Flash 上 DeepSeek Harness 28.9% 对 23.8%。到了前沿模型，同一份 DeepSeek Harness 0.2.2rc2 反而落后 Freehand 平均 5.8 个点。翻转来自模型能力，而不是这份 harness 本身写得很差。

同机五路 lockstep 用的是两个模型、五个 harness 都正常完成的 44 道题（共 440 次试验）。宏平均上 Freehand 最快（6.25 分钟，记为 1.00×），Pi 1.17×，官方 1.22×，DeepSeek Harness 1.28×，OpenCode 1.62×，也就是摘要里说的「其他 harness 平均要多花 17% 到 62% 的时间」。需要记住这是已完成任务的子集，不是主表那套全量任务。

## 🔬 最有意思的部分

轨迹把「笼子」写得很具体。ALE 上 Astra 的 Freehand 有 85.1% 的调用是多段管道或当场写的 Python，Codex 只有 51.5%；Codex 平均每个任务 11.6 次 `write_stdin` 轮询，Freehand 是 0；Claude Code 每个任务注入 38 到 199 条运行中提醒，在命令数相近时大约把模型回合翻倍。上下文编辑率随任务视野平滑上升：AutomationBench 只有 0.2%，TB-Science 是 58.6% 到 64.3%，OSWorld 2.1 因为还要插入和剪掉截图，达到 77.8% 到 91.7%。在一道配对都通过的 microarch-modeling 上，Freehand 在子任务边界做了六次锯齿回落，峰值上下文 48.7K（最低回到 6.9K），104 轮、8.60 美元；Codex 单边爬到 241.6K，114 轮、25.13 美元。

个案更尖。OSWorld 2.1 的 Task 029 上，Codex 走了 202 轮、花 19.53 美元拿 0 分，Freehand 用脚本加裁剪截图 25 轮、2.00 美元拿到 0.96；Task 038 上 Codex 545 轮、72.68 美元，Freehand 36 轮、1.52 美元拿到满分。ALE 的一份 78 页 PDF，OpenCode 的专用 read 工具把整份文件灌进上下文，后续 44 次调用累计 9.09M 输入、13.09 美元；Freehand 在磁盘上转文本再 grep，27 次调用、1.16M、2.66 美元，分数几乎一样。mini-swe-agent 的 30 秒超时打断了 Terminal-Bench 4 中 60%（38/63）的任务，ctr-optimization 上一轮里轮询了 334 次、403 次调用、70.77 美元，Freehand 把超时放到 24 分钟一次等完，42 次调用、2.28 美元。更刺的是处方本身：良性的蛋白对接评分任务 zdock，原生 Codex 三轮都在第一轮拒绝，Freehand 三轮全过；只把 Codex 系统提示换进 Freehand、其他不变，10 次里 10 次第一轮拒绝，而未改的 Freehand 是 10 次全过。提示里甚至没有生物安全条款。

## 🤔 我的判断

这是一篇把设计原则拿去硬对决的方法论文，同时也是一份对主流 harness 预设的测量。亮点有三。第一，11 个设置上分更高、更便宜，GUI 基准上不用官方桌面 MCP 也对赢，这不是边角优势。第二，消融把账算清楚了：处方和专用工具是掉分和烧钱的主因，自管理主要在长程上省钱，只留 bash 但扣住超时和清单的 mini-swe-agent 仍然输。第三，「拐杖变笼子」不是修辞，弱模型和前沿模型用同一套官方 harness 出现了完整翻转。

局限也要摊开。Pi 钉的是 0.87.1 或 1.5.2，不是后来的版本，拿今天的 Pi 直接对读要留余地。Gemini 只出现在 Terminal-Bench 4，lockstep 又只覆盖两边都完成的 44 题。安全边界被明确交给容器、虚拟机和权限系统，而不是提示词里的规则，这在工程上合理，但本文并不证明这套极简表面在越权、数据外带或提示注入上更安全。作者自己也写了，今天的前沿模型很大程度上还是在官方工具 schema 上做的后训练，如果直接用 shell、可编辑记忆和计费表来训练，优势还可能再拉开。

对工程的直接启发很硬：给强模型加工作流、加专用工具、加阈值压缩，先要假设这些决定可能已经在挡路；超时、记忆和花销反馈是杠杆，应该交给模型，沙箱和权限应该留在运行环境。一句话收束：**模型越强，最好的 harness 就越是那个决定得最少的。**

---

*觉得有启发的话，欢迎点赞、在看、转发。跟进最新 AI 前沿，关注我*
