---
month: 202612
week: 2
date: 2026-12-08
type: 动态解读
slug: HarnessAdapters
---

# 给一套 harness 训一小块 LoRA：Inkling 2 Mini 的 Pi 适配器一小时限时 pass@3 从 56.2% 到 70.8%，时间放宽就只剩省步骤；Qwen4 在 xhigh 上的适配器省 35% 到 59% token，但底座直接降到 low 档更省

你有没有遇到过这种情况：同一个开源模型，放进 Pi 里跑得很顺，换到另一套 coding agent 就变慢、变啰嗦，甚至老是调错工具。常见的解释是「这个模型没见过这套工具」。Hugging Face 这篇博客给的办法不是改 harness，也不是重新训模型，而是在底座上加一小块 LoRA，专门让它学会在某一套 harness 里干活。**问题是：这块针对 harness 的 LoRA 到底让模型变强了，还是只让它变省了；如果只是变省，直接把推理档位调低是不是更划算。**

这篇 **Harness Adapters for All, Now!** 由 Lysandre 发布在 Hugging Face 博客，日期 2026-12-07。它讲了三件事：harness-hub 给 Inkling 2 Mini 在六套 harness 里各训了一个适配器；怎么挑值得拿来做 RL 的任务；以及 Qwen4-35B-A3B 在最高推理档 xhigh 上的对照实验。看完我的感受是：**在 Inkling 上，适配器的主要收益是效率，准确率只在有时间上限、或者底座本来就不太会用这套 harness 的地方才明显上涨；在 Qwen4 的 xhigh 上，适配器省下的 token，底座把档位降到 low 或 high 也能省，而且省得更多。** 博客后半部分列的训练踩坑，尤其是 DSH 和 Pi 的默认配置，对不训练的人也有用。

## 核心摘要

harness adapter 是一小块加在语言模型上的 LoRA 权重，训练时底座冻结，harness 自己的循环原样保留，推理时加载或合并这块权重，在它训练时用的那套 harness 里使用。训练流程是：harness 在沙箱里跑任务，代理记录模型生成的 token，验证器判分，TRL 的异步 GRPO 只更新 LoRA。奖励在「做对」之上再偏好少用工具调用。

Inkling 2 Mini 在 Pi、Hermes Agent、Codex CLI、Oh My Pi、OpenCode、DeepSeek Harness（DSH）六套里各有一个适配器，都在 high 档训练。博客正文重点讲了 Pi 和 Hermes：Pi 适配器在 Terminal-Bench 2.1、每题一小时上限下，三次里至少过一次（pass@3）从 56.2% 到 70.8%；四小时上限下底座追上来，但适配器在双方都解出的题上输出 token 少 38%，工具调用少 22%。Hermes 适配器在 SWE-bench Pro hard 的 50 道题上，pass@3 从 36 道到 42 道。另外四套的数字在各自模型卡上：OpenCode 的 SWE-bench Pro pass@1 从 47.1% 到 64.7%，Oh My Pi 和 DSH 的准确率差异都不显著，收益在效率。

Qwen4-35B-A3B 在 xhigh 上、用 UltraTerminal Hard 训了同样六套。OpenCode、Pi、Oh My Pi、DSH 四个适配器在双方都解出的题上输出 token 中位数少 35% 到 59%，准确率估计常常略低，区间很宽；Codex 和 Hermes 几乎没省。省下的主要是推理 token。博客随后加了一个基线：把没改装的底座降到 high 或 low。在 Pi 上，底座 high 或 low 在 Terminal-Bench 2.1 上追平 xhigh 适配器，在 SWE-bench Pro 上超过它。反过来，xhigh 适配器不能降档用：在 high 档 Terminal-Bench 2.1 掉 10.6 点，在 low 档 SWE-bench Pro 掉 17.6 点。

## 信息卡

- **标题**：Harness Adapters for All, Now!
- **作者**：Lysandre（Hugging Face）
- **发布时间**：2026-12-07
- **原文**：[huggingface.co/blog/harness-adapters-for-all](https://huggingface.co/blog/harness-adapters-for-all)
- **合集**：[Inkling-2-Mini Harness adapters](https://huggingface.co/collections/harness-hub/inkling-2-mini-harness-adapters)，含六套适配器和各自的 GGUF（合并 Q8_0 加 F16 LoRA），以及训练任务集 [harness-hub/UltraTerminal](https://huggingface.co/datasets/harness-hub/UltraTerminal)
- **Qwen4 xhigh 预览**：六套 preview 已在 harness-hub 上，例如 [Qwen4-35B-A3B-pi-adapted-xhigh-preview](https://huggingface.co/harness-hub/Qwen4-35B-A3B-pi-adapted-xhigh-preview)
- **训练配方**：[TRL recipes 的 harness-adapters 目录](https://huggingface.co/spaces/trl-lib/trl-recipes)
- **与 12-03 的关系**：12 月 3 日的跨平台热点简报讲过 Inkling-2-Mini 的 Pi 适配器模型卡（一小时限时 pass@3 56.2% 到 70.8%，双方都解出的题上输出 token 约少 40%），但那条没有归档进本仓库，所以这篇是新建的完整解读

---

## 🎯 为什么这件事值得写

同一模型换 harness 结果不同，这件事已经被反复测到。博客开头直接说：同一个模型放进 Pi 和 Codex CLI，结果常常不一样，因为每套 harness 给模型的提示、工具和推进任务的方式都不一样。开源模型如果在你用的 harness 里练得少，就会花更多时间靠试错摸清工具怎么用。

常见的两条路是改 harness 去迁就模型，或者换一个更强的模型。harness adapter 是第三条：不动 harness，不动底座，只加一小块权重。它对本地部署友好：LoRA 可以运行时加载，也可以合并成一个模型；合集里六套都有 GGUF，能用 llama.cpp 跑。

但这篇最值得读的不是「适配器有用」，而是作者自己加的那个对照：既然适配器主要在省 token，那把推理档位调低是不是也能省？在 Qwen4 上答案偏向后者。

## 🏗️ 机制：harness adapter 是什么

**定义。** 一小块 LoRA，加在冻结的底座上，针对某一套 harness 训练。推理时可以和底座一起加载，也可以合并权重，只部署一个模型。

**训练回路。** harness 在 Hugging Face Job 的沙箱里跑任务，照常调用模型；一个代理记录模型生成的 token；验证器检查结果是否达标，比如跑测试；TRL 的 `AsyncGRPOTrainer` 从同一道题的多次尝试里学习，同时下一批尝试已经在跑。更新后的权重供下一次尝试使用。

**奖励。** 做对的尝试，工具调用越少分越高。Inkling-2-Mini 的配方消融（温度 1.0，学习率 1e-5）里，效果最好的是两条：对做对的 rollout，长度惩罚封顶在 65,536 token；把固定的 0.1 奖励加成，换成随工具调用次数递减的 `0.1·clip(1 − n_calls/30, 0, 1)`。这样 token 效率最好，下游分数不受损。

Qwen4 Pi 预览卡上的配置可以当作规模参考：LoRA r = 32，alpha = 64，只加在 10 个全注意力层的 `q_proj`、`k_proj`、`v_proj`、`o_proj` 上，专家层、线性注意力层和视觉塔冻结；200 步；4 张 B300。

**挑任务。** GRPO 比较同一道题的多次尝试，如果一组尝试奖励全一样，这组就没有相对学习信号。所以任务要让目标模型「有时对、有时错」。UltraTerminal 把 SWE-smith、SWE-Gym 的环境和用 Tasksmith 从合并 PR 生成的新题统一成 Harbor 格式，现在约 5k 道。UltraTerminal Hard 扩到 Terminal-Bench 4.1 的七个领域，约 2.3k 道，已完成难度判定的占 47.6%。在 1,060 道判定过的题上，GLM-5.3 四次全错 17.1%，四次全对 36.5%，中间三档混合 46.4%，平均通过率 61.1%。加上 Qwen3.8-27B（平均 47.7%，混合 38.6%），两模型合计 66.2% 的题对 RL 有信息量；20.3% 在两个模型上都全对，送去加难；13.5% 都没解出，隔离。来源池难度差很大，最难的 `mimo_code` 和 `mimo_cyber` 提供了 GLM-5.3 混合题的 65%。

一个 24 步的 Inkling 2 Mini 小规模试跑（Pi）比较了约 70 道 Hard 题和约 1.3k 道原始混合题：Hard 样本在第 16 步达到留出 dev 的峰值，第 24 步过拟合回基线。作者自己说这只能证明流程能跑、任务能学。

## 🧪 Inkling 2 Mini 六套结果

每个适配器都在它训练的那套 harness 里评测。博客正文只展开了 Pi 和 Hermes，另外四套的数字来自合集里的模型卡。

| 适配器 | Terminal-Bench 2.1（底座到适配器） | SWE-bench Pro hard 51（底座到适配器） | 双方都解出的题上的效率 |
| --- | --- | --- | --- |
| Pi | pass@3，1 小时：56.2% 到 70.8%；avg@3：44.2% 到 56.9%（+12.7 ± 6.4） | 单次，2 小时：66.7% 到 70.6%（+3.9 ± 14.5） | 输出 token 少 38%（TB 2.1）和 40%（SWE-bench Pro），工具调用少 22% 和 33% |
| Hermes Agent | avg@3，1 小时：60.9% 到 60.9% | pass@3，2 小时：72.0% 到 84.0%（36 道到 42 道，共 50 道） | 输出 token 少 40%（TB 2.1）和 37%（SWE-bench Pro） |
| Codex CLI | pass@3：64.6% 到 65.8%；avg@3：54.0% 到 55.3% | pass@3（50 道）：66.0% 到 74.0%；avg@3：46.7% 到 60.7%（+14.0 ± 9.9） | 输出 token 少 44%（TB 2.1）和 33%（SWE-bench Pro），其中推理 token 少 50% 和 42% |
| Oh My Pi | pass@3：69.0% 到 71.8%；avg@3：53.7% 到 53.9% | pass@3：78.0% 到 84.0%；avg@3：63.4% 到 68.0% | 输出 token 少 41%（TB 2.1）和 45%（SWE-bench Pro） |
| OpenCode | pass@1：56.1% 到 57.3% | pass@1：47.1% 到 64.7%（+17.6 ± 13.1） | 输出 token 少 30%（TB 2.1）和 14%（SWE-bench Pro） |
| DSH | pass@1：50.6% 到 51.7% | pass@1：66.0% 到 68.0% | 输出 token 少 20%（TB 2.1）和 15%（SWE-bench Pro） |

几处口径要注意：

- **准确率显著上涨的只有少数格子。** Pi 的一小时 Terminal-Bench 2.1，Hermes 的 SWE-bench Pro pass@3，Codex 的 SWE-bench Pro avg@3，OpenCode 的 SWE-bench Pro pass@1。Oh My Pi 和 DSH 的模型卡明说准确率差异都不显著，收益是效率。
- **时间上限决定 Pi 的结论。** Pi 模型卡上，4 小时上限的 avg@3 从 58.1% 到 61.0%（+3.0 ± 4.7，不显著）；上下文放到 256k、每轮输出 64k、4 小时，适配器 avg@3 反而 56.2% 对底座 57.3%。一小时预算下的涨幅集中在 55 道中等题（+14.5 ± 8.3），难题上 +6.7 ± 9.6，在噪声内；超时次数从 267 次尝试里的 124 次降到 67 次。同一小时内，适配器在 25 分钟时就达到底座一小时的最终 pass@3。
- **评测环境和 Inkling 官方模型卡不同。** Pi 模型卡写明，他们的底座分数低于 Inkling-2-Mini 官方卡（那张卡用 Pi v0.83.0 在 Terminal-Bench 2.1 上 71.6%），因为这里用 Pi 1.7.0、HF Sandboxes 和一份 vLLM nightly。只能在同一张卡内部比底座和适配器。
- **DSH 卡上写了压缩修正。** 评测时把 DSH 的 compaction 设成 `headroomTokens: 0`，原文说明默认值是按 1M 窗口定的，在 131k 窗口上会在 32k 就开始压缩。

行为上也有变化。Hermes 模型卡从 agent 日志里统计：双方都解出的 29 道 SWE-bench Pro 题上，适配器回合少 27%，推理 token 少 54%，第一次编辑从第 34 回合提前到第 23 回合，最后一次编辑后重跑测试的比例从 81% 到 93%。

## 🔬 Qwen4-35B-A3B 在 xhigh 上：省 token，但底座降档更省

Inkling 那组问的是「给模型更难的任务会怎样」；Qwen4 这组问的是「底座已经在最高推理档时，适配器还能加什么」。六套都在 xhigh、用 UltraTerminal Hard 训练。博客说这些适配器「很快发布」，现在 harness-hub 已经挂出了六套 xhigh preview。

**训练曲线分成两组。** 约 1.1k 道 UltraTerminal Hard 题、最多 300 步，OpenCode、Pi、Oh My Pi、DSH 的每道解出 rollout 输出 token 持续下降，Codex 和 Hermes 基本停在起点附近。Terminal-Bench 2.1 和 SWE-bench Pro 上也是同样的分组。

**省的是推理，不是答案。** 在 Pi 下，推理 token 大约减半，可见答案和工具调用参数降得少得多，推理占输出的比例在 SWE-bench Pro 上从 67% 到 59%。Pi 预览卡上的分项：推理 token 0.53 倍（SWE-bench Pro）和 0.49 倍（TB 2.1），答案加参数 0.76 倍和 0.64 倍。

| Qwen4 xhigh 适配器（预览卡） | SWE-bench Pro avg@3 | TB 2.1 avg@3 | 双方都解出的题上输出 token |
| --- | --- | --- | --- |
| Pi | 83.0% 到 80.4%（−2.6） | 79.4% 到 74.6%（−4.8） | 0.64 倍和 0.53 倍 |
| Oh My Pi | 64.7% 到 68.0%（+3.3） | 61.4% 到 65.2%（+3.7） | 0.43 倍和 0.46 倍 |
| OpenCode | 84.3% 到 77.1%（−7.2） | 80.9% 到 78.2%（−2.7） | 0.64 倍和 0.65 倍 |
| DSH | 76.7% 到 76.0%（−0.7） | 74.3% 到 67.8%（−6.5） | 0.59 倍和 0.56 倍 |
| Codex CLI | 57.5% 到 60.1%（+2.6） | 60.3% 到 60.3%（0.0） | 0.98 倍和 0.93 倍 |
| Hermes Agent | 81.7% 到 80.4%（−1.3） | 82.0% 到 78.7%（−3.3） | 0.81 倍和 0.78 倍 |

这些差值的 95% 区间都包含 0，OpenCode 的 TB 2.1 pass@3 −6.2 点区间是 [−12.3, 0.0]，卡上说在显著边缘。预览卡也提醒，「没有统计显著差异」不等于「相等」。

**固定 token 预算下看，适配器显得很强。** Oh My Pi、xhigh、avg@3，每题输出 token 上限从 0 到 120k：在 32k 预算下，适配器在 TB 2.1 上 59% 对底座 xhigh 的 41%，SWE-bench Pro 上 48% 对 5%。

**加上降档基线后，结论变了。** Pi、avg@2。博客图 12 只画了曲线，具体数字取自 Pi 的 xhigh 预览卡：

| Pi | TB 2.1 avg@2 / 每次尝试输出 token | SWE-bench Pro avg@2 / 每次尝试输出 token |
| --- | --- | --- |
| 底座 low | 71.0% / 17.4k | 77.5% / 20.3k |
| 底座 high | 75.3% / 18.0k | 72.5% / 22.4k |
| 底座 xhigh | 81.5% / 42.1k | 82.4% / 49.5k |
| xhigh 适配器 | 75.3% / 24.4k | 79.4% / 30.5k |

xhigh 适配器在 32k 预算下仍赢底座 xhigh，但没改装的底座 high 或 low 在 TB 2.1 上追平它，在 SWE-bench Pro 上超过它。预览卡的原话是：所有设置都解出的题上，底座 low 或 high 比这个适配器少用约 30% 到 35% 输出 token；32k 预算下 SWE-bench Pro 底座 low 解出 74%，high 66%，适配器 50%。卡上的建议是，想省 token 先试底座 low，这个适配器只适合你本来就要在 xhigh 跑 Pi 的情况。其他五套的预览卡都写明，降档对照只在 Pi 上做过。

**xhigh 适配器不能降档用。** 推理时把档位调低，准确率明显低于同档位的底座：high 档 TB 2.1 pass@2 −10.6 点 [−18.8, −2.4]，low 档 SWE-bench Pro avg@2 −17.6 点 [−30.4, −4.9]，而且省得也少（high 档 token 0.75 到 0.79 倍）。原因是它学的是压缩 xhigh 的长推理。作者把这批 xhigh 运行定位为实验性预览，并在直接训 low 和 high 档的 Pi 适配器。

## ⚠️ 训练时踩到的 harness 默认配置

博客列了五类要盯的训练信号，其中「harness 执行是否健康」一节给出了几个 harness 自己的坑，表面上都像模型出错：

1. **DSH 的压缩预留。** DSH 默认 65k 的 compaction headroom 是按 1M 上下文窗口定的，放到 131k 窗口上，压缩阈值被压到 32k。19 个 Terminal-Bench 试验里压缩了 452 次，72% 的尝试时间花在压缩上；86 次尝试里 41 次超时，其他 harness 是 1 到 14 次。把这段额外预留清零后恢复。
2. **Pi 的隐藏单次上限。** 不在 Pi 模型目录里的模型，会继承一个隐藏的每次调用 16,384 token 上限。89 条 Terminal-Bench rollout 里 17 条在推理中途被截断，17 条全部失败。在 `models.json` 里写上 `maxTokens` 后解决。
3. **Pi 把 `- ` 开头的提示当命令行参数。** 任务提示以 `- ` 开头时，Pi 一秒内崩掉，报未知 CLI flag。在提示前加 `"--"` 解决。
4. **Codex 的辅助请求被误标。** Codex 的上下文压缩会发一个不带工具的请求，采集代理把它标成 auxiliary，Codex 自己却记成 agent 步骤，长任务上约 12% 的 rollout 因此被训练拒收，直到 OpenEnv 把辅助步骤对齐。

另外几类信号：

- **每步任务组数。** 梯度累积 GA 8 时，Hermes 和 OpenCode 每步约 3 组（均值 3.2 和 3.1，常掉到 1 或 2），Pi 4.9；GA 16 后平均提升 2.5 到 3.5 倍，Pi 12.2、OpenCode 10.7、Hermes 8.7。每步只有 1 到 3 组，说明长 rollout 把一个 batch 塞满了，更新会抖。
- **截断率。** Inkling-2-Mini 的 DSH 运行，32k token 预算下平均 27.5% 的 rollout 被截断，65k 下 13.2%。更早一次 Pi 运行，32,768 的上下文上限截掉了 38% 的 coding rollout（16 到 23 次工具调用后），因为 Pi 以为窗口是 128k，从不压缩；这些被截的 rollout 86% 得零分，coding 奖励停在 0.32 到 0.38。UltraTerminal Hard 上，把 token 上限从 8k 提到 24k，49 道原本被截断的全错题里 53% 变成可解或有混合信号。
- **零优势组。** 未过滤的 coding 混合里 53.4% 的组没有学习信号，未过滤难题 45.5%，按历史结果去掉总对和总错的题后降到 23.2%。过滤后的运行起点奖励也更高（0.60 对 0.34 到 0.40）。零优势组超过 40% 到 50% 时，要分清是全对还是全错，两种修法相反。
- **环境故障。** 一次 Inkling-2-Mini 训练审计里：60 秒的验证器超时让 Cedar 和 OpenFGA 的 24% rollout 报错，而成功检查的中位耗时是 68 秒；490 道 SWE-smith Python 题里，评分用 `testbed` 环境、agent 默认 shell 用 base Python，1,214 次 rollout 报找不到 pytest；9 次评分器崩溃没写 `reward.txt`，坏补丁被静默丢弃而不是记零；38 道题 704 次 rollout 因镜像路径让沙箱 `labels.name` 超过 100 字符而一步都没跑。
- **防作弊规则的误伤。** safeagents 在 Qwen3.8 和 Inkling 运行里标记了 943 次工具调用，166 次硬拦、777 次可疑。但 Qwen3.8-27B 五次运行的 147 次拦截里，15 次 `code.verifier_path_reference` 有 14 次是 agent 在给题目指定的交付物写单测；一次 Inkling-2-Mini 运行里，网络拒绝名单把 625 次 rollout 记零，因为 Cedar 沙箱没有本地 `cedarpy`，agent 只能上网找文档。

## 🛡️ 顺带：UltraCyber 防御性修复

博客最后用 UltraCyber 做领域专项：约 6.5k 道多文件和策略任务，Qwen4-35B-A3B-1202 在 Pi 上平均通过率 61.9%，全错 17.3%，全对 30.0%，混合 52.7%。300 步的 Pi 训练里，不同 checkpoint 在不同基准上最好，于是把第 100、200、300 步的 LoRA 按 0.15、0.35、0.50 加权平均。合并后的适配器在 Patch-Eval（230 个 CVE）上从 41.1% 到 48.0%（+6.9 点，空补丁失败从 204 降到 109），cwe-bench 从 7.6% 到 10.3%（+2.6 点，p = 0.12，在噪声内），输出 token 每 rollout 少 8% 到 11%。这部分和 harness 适配关系不大，主要说明 checkpoint 选择和权重平均。

## 🧭 对 Byron：Pi、DSH、同一模型换 harness

1. **先查 harness 默认值，再比模型。** 这篇和 12 月 3 日那条 Vibe 默认温度 0.2 是同一类问题：DSH 的压缩预留、Pi 对目录外模型的 16,384 单次上限，都能把一个正常模型跑成大量超时或失败。你在 Mac mini 上用 Pi 或 DSH 跑本地模型时，先确认三件事：模型是否在 Pi 的目录里，不在就在 `models.json` 里显式写 `maxTokens`；DSH 的 `headroomTokens` 是否按你实际的上下文窗口设置；提示或任务文本是否可能以 `- ` 开头。
2. **同一模型换 harness，先对齐默认配置再看分数差。** 六套 Inkling 适配器各自只在训练的 harness 里评测，而各卡的底座分数本身就差很多，例如 TB 2.1 底座 pass@3 在 Pi 卡上 56.2%，在 Hermes 卡上 69.8%，评测栈和口径也不完全一样。跨 harness 的比较必须固定上下文、输出上限、压缩策略和时间上限，否则 harness 差异里混着默认配置差异。
3. **什么时候值得训 adapter。** 在 Inkling 上，适配器最划算的场景是有时间或预算上限的长任务，或者底座在某套 harness 里明显不会用工具（OpenCode 的 SWE-bench Pro 底座 47.1%，适配器 64.7%）。如果你的任务不卡时间，Inkling Pi 模型卡自己写了：时间充裕时它不会让模型更强，只是同样的题走得更短。自己训一个小模型的成本，博客给的例子是 LFM3-1.7B 加 Pi，在 Hugging Face Jobs 上两张 H200 约 10 美元。
4. **什么时候只降推理档位更划算。** 目标是省 token，而且模型有可调的推理档位时，先做降档对照。Qwen4 在 Pi 上的结果是：底座 low 或 high 的准确率和 xhigh 适配器没有显著差异，输出 token 还少约 30% 到 35%。这个对照只在 Pi 上做过，DSH 和其他 harness 上没有数据，需要自己测。
5. **别把高档训练的 adapter 降档用。** xhigh 适配器在 high 和 low 档都低于同档底座。要用低档，就在低档直接训，或者直接用底座低档。
6. **效率比较只看双方都解出的题。** 博客和模型卡都这样算，避免把「没做完就停了」算成省。自己做对照时也按这个口径，同时记录 pass 率、输出 token、工具调用和解题时间。

## 🤔 我的判断

**定位：** 这是一篇配方加经验总结，不是一篇有统一主实验的论文。它把 harness adapter 的训练方法、任务筛选和训练踩坑公开出来，同时诚实地报告了一个对自己不利的基线。

**亮点：**

- 把「适配器省 token」和「降推理档位省 token」放在一起比，而且把结果写进了 Qwen4 预览卡的醒目位置：「使用前先试底座 low 档」。
- 训练踩坑写得很具体，有次数、比例和修法，DSH、Pi、Codex 三条都能直接对照自己的配置。
- 任务筛选讲清了 GRPO 的前提：全对或全错的组没有梯度，所以要按目标模型打难度分。
- 六套 Inkling 适配器和六套 Qwen4 xhigh 预览都公开，包括 GGUF。

**问题与局限：**

- 博客正文对 Inkling 六套只展开了 Pi 和 Hermes，其余四套要去模型卡看，而且各卡的 pass@k 口径不同。
- Qwen4 的降档对照只在 Pi 上做过，不能直接外推到 DSH、OpenCode、Oh My Pi。
- 准确率区间普遍很宽，很多差值包含 0。
- 评测栈（Pi 版本、HF Sandboxes、vLLM nightly）和 Inkling 官方模型卡不同，跨来源比分数会失真。
- UltraTerminal Hard 的 24 步试跑在第 24 步回到基线，难任务能不能带来更大收益还没有结论。

**对工程的直接启发：**

1. 比较 harness 前先把默认配置拉平：上下文窗口、单次输出上限、压缩阈值、时间上限。
2. 想省 token，先扫一遍推理档位，再考虑训练。
3. 要训适配器，先用目标模型在目标 harness 里给任务打难度分，去掉全对和全错的题。
4. 训练中盯三类曲线：丢弃的任务数、截断率、每步任务组数，它们比奖励曲线更早暴露 harness 和基础设施的问题。

一句话：harness adapter 主要让模型在一套 harness 里少走弯路，而不是让它更能干；在 Qwen4 的 xhigh 上，把底座降到 low 档就能拿到同样的准确率和更少的 token，所以先降档，再考虑训练。

---

*觉得有启发的话，欢迎点赞、在看、转发。跟进最新 AI 前沿，关注我*
