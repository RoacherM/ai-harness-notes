---
month: 202612
week: 3
date: 2026-12-21
type: 动态解读
slug: Qwen4-Pi-LoRA
---

# 一个 LoRA 同时管住 low、high、xhigh：Qwen4-35B-A3B-pi-adapted 在 Pi 里解题率基本不变，SWE-bench Pro Hard 每道解出题少输出 19% 到 33% token；但它发布的合并 GGUF 只有 60 GB 的 Q8_0，本地部署要自己把 13.8 MB 的 LoRA 挂到低比特底座上

你有没有遇到过这种情况：给本地模型配了一个省 token 的适配器，结果只在某一个推理档位好用，一切档就掉分。Hugging Face 的 harness-hub 12 月初给 Qwen4-35B-A3B 发的 Pi 适配器就有这个问题：xhigh 预览版在 xhigh 上省 36% 到 47% 输出 token，但降到 high 或 low 就明显低于底座。**问题是：能不能只训一个 LoRA，让它在 low、high、xhigh 三档都省 token，又不掉解题率。**

这篇看的是 Hugging Face 博客 [The finest Qwen4 harness adapters](https://huggingface.co/blog/qwen4-harness-adapters)（2026-12-18，作者 Younes B），以及适配器卡 [harness-hub/Qwen4-35B-A3B-pi-adapted](https://huggingface.co/harness-hub/Qwen4-35B-A3B-pi-adapted) 和 GGUF 卡 [harness-hub/Qwen4-35B-A3B-pi-adapted-GGUF](https://huggingface.co/harness-hub/Qwen4-35B-A3B-pi-adapted-GGUF)。看完我的感受是：**这次的办法很朴素，同一批任务在三档各跑一遍，三档的 GRPO 损失分开算再平均；结果是解题率差值的 95% 区间六组全部包含 0，同档对比下每道解出题的输出 token 在 Terminal-Bench 2.1 少 9% 到 11%，在 SWE-bench Pro Hard 少 19% 到 33%。真正要留意的是本地这一侧：官方只发了 60 GB 的合并 Q8_0，量化底座挂 LoRA 的效果没有评过。**

## 核心摘要

Qwen4-35B-A3B-pi-adapted 是加在 Qwen/Qwen4-35B-A3B 上的一块 LoRA，专门面向 Pi coding agent，一个适配器覆盖 low、high、xhigh 三档推理。训练用 TRL 的 AsyncGRPOTrainer，任务是 UltraTerminal hard 子集的 447 道软件工程和终端任务，每道任务在三档各出现一次。一个 GRPO 步里，同一道任务在三档各采一组 rollout，每档只在自己这一组内部算优势，三档损失各占三分之一后相加更新。奖励是验证器的 0 或 1，解出的 rollout 再加长度惩罚和少用工具的奖励，长度惩罚随输出长度线性增长，在 8k、16k、32k token 处封顶，对应 low、high、xhigh。

发布的是第 140 步（共 150 步）。评测在 Pi 1.8.0 下进行，Terminal-Bench 2.1 共 89 题、每次 4 小时上限，SWE-bench Pro Hard 共 51 题、每次 2 小时上限，每题跑 3 次取平均解题率 avg@3。六个设置里，适配器相对底座的 avg@3 差值是 Terminal-Bench 2.1 的 −4.5、+1.4、+1.6 点，SWE-bench Pro 的 −1.0、0.0、0.0 点（按 low、high、xhigh 排列），95% 区间全部包含 0。同档、双方都解出的题上，每道解出题的输出 token 比例是 0.89 倍到 0.91 倍（Terminal-Bench 2.1）和 0.67 倍到 0.81 倍（SWE-bench Pro），工具调用分别少 7% 到 8% 和 9% 到 17%。标题里的口号是「Think like high, spend like low」：在 SWE-bench Pro Hard 上，适配器在 high 档每道解出题的输出 token 比底座在 low 档少 21%，而两者在 high 档的解题率都是 69.3%。

## 信息卡

- **标题**：The finest Qwen4 harness adapters: a single LoRA adapter for efficient agentic coding at every reasoning level
- **作者**：Younes B（ybelkada，Hugging Face）
- **发布日期**：博客 2026-12-18；适配器和 GGUF 仓库创建于 2026-12-18 13:28（台北时间），最后更新 2026-12-19 21:27（台北时间）
- **原文**：[huggingface.co/blog/qwen4-harness-adapters](https://huggingface.co/blog/qwen4-harness-adapters)
- **权重**：[适配器](https://huggingface.co/harness-hub/Qwen4-35B-A3B-pi-adapted)（Apache 2.0）· [合并 GGUF 与独立 LoRA GGUF](https://huggingface.co/harness-hub/Qwen4-35B-A3B-pi-adapted-GGUF)
- **前作**：[Harness Adapters for All, Now!](https://huggingface.co/blog/harness-adapters-for-all)（本仓库 12 月 8 日已归档）
- **归档说明**：12 月 21 日全网热点聚合里 Byron 勾选的一项，本仓库此前没有这篇的笔记

---

## 🎯 为什么这件事值得写

harness adapter 这条线在本仓库 12 月 8 日的归档里已经出现过。当时的结论是：在 Qwen4 的 xhigh 上，适配器省下的 token，底座直接降到 low 或 high 也能省，而且省得更多；xhigh 适配器不能降档用。所以这次真正的变化不是「又发了一个适配器」，而是它把适配器的适用范围从单一档位扩到了三档，并且把目标从「比同档底座省」推进到「在 high 档比底座 low 档还省」。对本地跑 Pi 的人来说，这意味着不用为每个档位准备一份权重。

## 🏗️ 和之前几版的区别

| 版本 | 训练档位 | 做法 | 官方结果 |
| --- | --- | --- | --- |
| 12 月 7 日六套 xhigh 预览（Pi、OpenCode、Oh My Pi、DSH、Codex、Hermes） | 只在 xhigh | 每套 harness 各训一个 LoRA | Pi 预览在 xhigh 上 SWE-bench Pro 输出 token 为 0.64 倍、Terminal-Bench 2.1 为 0.53 倍；降到 high 时 Terminal-Bench 2.1 pass@2 掉 10.6 点，降到 low 时 SWE-bench Pro avg@2 掉 17.6 点 |
| [pi-adapted-deprecated](https://huggingface.co/harness-hub/Qwen4-35B-A3B-pi-adapted-deprecated) | 只在 high | 取同一次 high 档训练的第 30 步和第 50 步做权重平均，再在三档评测 | 三档、两个基准上输出 token 为底座的 0.87 倍到 0.98 倍，即少 2% 到 13% |
| 本次 pi-adapted | low、high、xhigh 同时 | 同一批任务在三档各跑，三档 GRPO 损失平均 | 解题率差值区间全部包含 0，输出 token 少 9% 到 33% |

博客对「单档训练不能跨档」给了一个可能的解释：chat template 会在系统提示里改一句话，告诉模型该用多大的推理力度，只在一档训练的适配器只见过这句指令的一种写法。博客也提到，早期在 Qwen3.8-27B 上观察到的是同一档位跨 harness 迁移较好，社区也有类似反馈。

## 🔬 训练配方：三档损失平均，加上一个足够强的长度惩罚

**基线配方。** 447 道 hard 任务复制到三档，每档一组 rollout。损失为

$$
\mathcal{L}_{\mathrm{multi}}(\theta)=\frac{1}{3}\sum_{e\in E}\mathcal{L}_{\mathrm{GRPO}}^{(e)}(\theta)
$$

奖励写成 $r_i=v_i(1+b_i)$，其中 $v_i$ 是验证器结果，$b_i$ 是长度项和工具项的效率调整。长度惩罚是 $0.2\min(1,T/L_e)$，封顶 $L_e$ 为 8k、16k、32k；工具奖励是 $0.2\max(0,1-N/30)$，三档共用 30 次工具调用的预算。优势用默认 GRPO 归一化，即减去组均值再除以组标准差。

**模型卡给出的其他训练细节：**

| 项目 | 设置 |
| --- | --- |
| 方法 | TRL main 的 AsyncGRPO，LoRA，每档一个损失再平均（每档权重上限 3） |
| 环境与 harness | Harbor 任务，rollout 在 HF Sandboxes 里跑；Pi 1.8.0，temperature 1.0 |
| 学习率 | 2e-5，常数 |
| LoRA | r = 32，alpha = 64，dropout 0，只作用在 10 个全注意力层的 q、k、v、o 投影；专家层、线性注意力层和视觉塔冻结 |
| 批大小 | 梯度累积 22，tree-packed 行最长 65,536 token |
| 硬件 | 单节点 4 张 NVIDIA B300，2 张跑 vLLM，2 张跑训练 |

**为什么最后选了最简单的基线。** 博客试了几种文献里常见的改法：去掉标准差归一化（Dr. GRPO 的均值中心化）、按底座在各档解出题的 token 中位数调整长度惩罚、给长度惩罚设下限、在 xhigh 保留一个很小的随档位递减的惩罚、过滤掉总是解出的任务。结果是：

| 运行与检查点 | Terminal-Bench 2.1 avg@3 变化 | SWE-bench Pro Hard avg@3 变化 | 六组平均变化 | 输出 token |
| --- | --- | --- | --- | --- |
| 基线，第 140 步 | −4.5 / +1.4 / +1.6 | −1.0 / 0.0 / 0.0 | −0.4 | −19% |
| 过滤数据 + 调整奖励，第 150 步 | +5.2 / +3.3 / −0.2 | +7.2 / +5.9 / −3.9 | +2.9 | −7% |
| 过滤数据 + 下限奖励，第 100 步 | −0.8 / +1.4 / −0.6 | +3.9 / +4.6 / +1.6 | +1.7 | −6% |
| J1c，第 180 步 | 0.0 / +5.2 / +2.4 | +2.9 / +1.3 / −2.9 | +1.5 | −5% |

准确率最好的几组省 token 最少。博客的解释是：过滤掉总是解出的任务、给惩罚设下限、去掉标准差归一化，都会削弱缩短输出的信号。在 xhigh 上，所有运行都和底座相差约 4 点以内。基线第 140 步是表中唯一在六个设置里输出 token 和工具调用都少于底座的检查点。

博客对默认归一化的分析值得单独记下来。当一组 rollout 全部解出时，正确性奖励 1 在减均值时抵消，优势约等于 $(b_i-\bar b)/\mathrm{std}(b)$。这会带来两个问题：一是很小的效率差别被放大到和「对错」信号差不多大；二是 high 档的长度惩罚斜率本来只有 low 档的一半，但分子分母同时缩放，这个差别被约掉，于是 high 档受到和 low 档一样强的缩短压力。训练曲线也印证了这一点：基线从第 1 到 20 步到第 101 到 120 步，每条 rollout 的平均输出从 8.9k 到 6.7k（low，−25%）、10.3k 到 8.4k（high，−19%）、18.8k 到 16.2k（xhigh，−14%）；但到第 150 步，high 和 low 的 10 步平均已经是 6.5k 和 6.4k，两档几乎一样长。

**检查点的选择也说明训练曲线不够用。**

| 基线检查点 | 六组平均 avg@3 变化 | 每道解出题输出 token |
| --- | --- | --- |
| 第 100 步 | +0.7 | −12% |
| 第 120 步 | −12.8 | −28% |
| 第 140 步 | −0.4 | −19% |
| 第 150 步 | −1.0（Terminal-Bench low 只评了一部分） | 约 −21% |

第 120 步省得最多，但平均掉了 12.8 点；第 150 步在 SWE-bench Pro low 档比底座低 7.8 点。博客说训练曲线看不出模型是否还在解同样的题，只能逐个检查点在每一档做端到端评测。

## 🧪 完整评测数据

| 基准 | 档位 | avg@3 底座到适配器 | 差值 [95% 区间] | 每道解出题输出 token | 每道解出题工具调用 | 题目（计分 / 双方都解出） |
| --- | --- | --- | --- | --- | --- | --- |
| Terminal-Bench 2.1 | low | 66.9% 到 62.4% | −4.5 [−10.7, +1.9] | 13.7k 到 12.5k（0.91 倍） | 26 到 24（0.93 倍） | 86 / 63 |
| Terminal-Bench 2.1 | high | 67.2% 到 68.6% | +1.4 [−4.3, +6.8] | 14.3k 到 12.9k（0.90 倍） | 27 到 24（0.92 倍） | 86 / 67 |
| Terminal-Bench 2.1 | xhigh | 74.8% 到 76.4% | +1.6 [−3.7, +6.8] | 37.4k 到 33.4k（0.89 倍） | 43 到 40（0.92 倍） | 86 / 71 |
| SWE-bench Pro Hard 51 | low | 66.0% 到 65.0% | −1.0 [−8.5, +6.9] | 25.2k 到 16.9k（0.67 倍） | 52 到 46（0.87 倍） | 51 / 42 |
| SWE-bench Pro Hard 51 | high | 69.3% 到 69.3% | ±0.0 [−7.8, +8.5] | 26.0k 到 18.8k（0.72 倍） | 54 到 45（0.83 倍） | 51 / 42 |
| SWE-bench Pro Hard 51 | xhigh | 84.3% 到 84.3% | ±0.0 [−5.2, +5.2] | 47.7k 到 38.7k（0.81 倍） | 84 到 76（0.91 倍） | 51 / 45 |

口径说明：avg@3 是三轮的平均解题率，只算双方都有评分的题（发布检查点在 Terminal-Bench 2.1 是 89 题中的 86 题，SWE-bench Pro 是全部 51 题）；区间是按题做的 bootstrap。输出 token 和工具调用是双方在同一档都解出的题上、按解出的尝试求均值，输出 token 包含推理部分。

**评测设置：** Pi 1.8.0，推理档位通过 chat_template_kwargs.reasoning_effort 逐请求设置，temperature 1.0，256k 上下文，单次模型调用最多 64k 输出 token，每次尝试最多 100 个 agent 步；vLLM 0.35.0rc1.dev384 配 transformers 5.25.1，--tokenizer-mode hf，底座 revision 849378c8；评测时适配器已合并进底座权重，合并方式和 GGUF 发布一致；HF Sandboxes 开放联网；agent 超时算失败。

**延迟和步数：** 官方没有公布端到端延迟或耗时。能看到的只有工具调用次数，它大致反映 agent 步数：Terminal-Bench 2.1 少 7% 到 8%，SWE-bench Pro 少 9% 到 17%。

**跨档对比：** 博客标题说适配器在 high 档比底座在 low 档少 21% 输出 token。模型卡的表里没有直接给出底座 low 档在「两者都解出」题目上的输出 token，所以这个 21% 的对照集合和表中同档比例的集合不同，博客也提醒图 1 的 token 统计只用了所有展示模型都解出的题。

**防泄漏检查：** 发布前核对了请求确实打到目标模型、评分和试验日志一致。SWE-bench Pro 没有发现答案泄漏；Terminal-Bench 上底座和适配器都在少数题上查到了公开解答，去掉这些题后结果变化不到 1 个百分点。

## 📦 权重与本地运行

| 文件 | 大小 | 说明 |
| --- | --- | --- |
| 适配器 safetensors | 约 28.7 MB（仓库占用） | 配合 vLLM 的 --enable-lora 使用 |
| Qwen4-35B-A3B-pi-adapted-Q8_0.gguf | 59,979,714,848 字节，约 60 GB | 合并后量化；其中 22 GB 是底座的逐层 n-gram 嵌入表；文件还带多 token 预测头，llama.cpp 加载时跳过 |
| Qwen4-35B-A3B-pi-adapted-lora-F16.gguf | 13.8 MB | 只有 LoRA，用 llama.cpp 的 --lora 挂到底座 GGUF 上 |

**llama.cpp 跑合并 Q8_0：**

~~~sh
llama serve -hf harness-hub/Qwen4-35B-A3B-pi-adapted-GGUF:Q8_0 -c 262144 --jinja --alias qwen4-pi \
    --chat-template-kwargs '{"reasoning_effort": "high"}'
~~~

**或者把 LoRA 挂到底座 GGUF：**

~~~sh
hf download harness-hub/Qwen4-35B-A3B-pi-adapted-GGUF Qwen4-35B-A3B-pi-adapted-lora-F16.gguf --local-dir .
llama serve -hf ggml-org/Qwen4-35B-A3B-GGUF:Q8_0 --lora Qwen4-35B-A3B-pi-adapted-lora-F16.gguf -c 262144 --jinja \
    --alias qwen4-pi --chat-template-kwargs '{"reasoning_effort": "high"}'
~~~

然后用 pi install git:github.com/huggingface/pi-llama 接入，再运行 pi --model llama-cpp/qwen4-pi。

**量化档位与内存：** 官方 GGUF 仓库只有合并 Q8_0 和独立 LoRA 两个文件，没有发布更低比特的合并版本，也没有给推荐量化档位或内存需求。作为参照，ggml-org 的底座 GGUF 文件大小是 Q2_K 约 27.9 GB、Q4_K 和 Q4_K_M 约 32.9 GB、Q8_0 约 49.0 GB（按仓库文件树分片相加），所以想在内存较小的机器上跑，只能走「低比特底座 + 13.8 MB LoRA」这条路。GGUF 只包含文本模型，不含视觉塔。

**两个容易踩的配置：** vLLM 必须加 --tokenizer-mode hf，否则新版 vLLM 会用自己的 Qwen4 renderer，而适配器没有在那上面评测过；Pi 的 models.json 里要写 "api": "openai-completions"，否则 Pi 会用 Responses API，适配器没有在那上面训练或评测。

## ⚠️ 局限与社区反馈

- **GGUF 没有在 llama.cpp 上复评。** GGUF 卡原话是：这些分数来自 vLLM 以 BF16 服务的合并模型，这个 GGUF 没有通过 llama.cpp 重新评测，Q8_0 量化可能让结果略有变化；官方也没有在量化底座上评测过 --lora 的用法。
- **准确率区间很宽。** 六组差值的区间都包含 0，最大的一组是 Terminal-Bench 2.1 low 档 −4.5 点，区间从 −10.7 到 +1.9。所以「解题率不变」应理解为「没有测出显著变化」。
- **只在 Pi 1.8.0 上评测。** 适配器是为 Pi 训练的，换到其他 harness 的效果没有数据。
- **社区反馈很少。** 截至 2026-12-21 中午（台北时间），适配器仓库没有讨论帖，GGUF 仓库只有一条讨论，内容是社区提交独立 LoRA GGUF 文件，官方随后采纳。没有找到第三方复现或本地实测的反馈。

## 🧭 对 Byron：Pi、本地量化、同 harness 对照

1. **它和你的主力栈直接对口。** 你在 Mac mini 上用 Herdr 驱动 Pi，这个适配器只针对 Pi，省的是输出 token 和工具调用。如果你本地已经在跑 Qwen4-35B-A3B，它是一个低成本的候选：LoRA 只有 13.8 MB。
2. **不要直接下 60 GB 的合并 Q8_0。** 除非 Mac mini 的统一内存足够大，否则更实际的是把 LoRA 挂到你现在用的低比特底座上。但这条路官方没有评测过，量化底座上 LoRA 的收益是否还在，只能自己测。
3. **对照要在同一个 Pi 版本、同一档位下做。** 官方评测固定在 Pi 1.8.0、256k 上下文、100 步上限。建议用你自己的任务集，在 low 和 high 两档分别跑「底座」和「底座 + LoRA」，记录解题情况、输出 token、工具调用次数和总耗时，每题至少跑 3 次。官方在 low 档 Terminal-Bench 2.1 上是 −4.5 点，如果你主要用 low 档，这一档要重点看。
4. **先比档位，再比适配器。** 12 月 8 日那篇的教训仍然适用：省 token 的第一选择往往是降档。这次的新卖点是适配器 high 档比底座 low 档还省 21%，所以值得把「底座 low」「底座 high」「适配器 high」三组放在一起比，看在你的任务上是否成立。
5. **接入方式别改默认。** 如果用 vLLM 服务，保留 --tokenizer-mode hf；Pi 侧固定 openai-completions。

## 🤔 我的判断

**定位：** 一次针对 Pi 的效率型 LoRA 更新，核心贡献是把单档适配器扩展成三档通用，并用完整的消融说明为什么最朴素的配方最好。

**亮点：**

- 三档损失平均的做法简单，且在六个设置里解题率差值区间全部包含 0。
- 博客把失败的改法也写出来了，解释了默认 GRPO 归一化在全对组里放大效率差异、抹平档位差别的机制。
- 检查点选择过程公开，第 120 步省 28% 但掉 12.8 点，说明只看训练曲线会选错。
- 防泄漏检查和评测配置写得具体，可复现。

**问题与局限：**

- 官方只发了 60 GB 的合并 Q8_0，没有低比特版本，也没有 llama.cpp 或量化底座上的复评。
- 没有延迟数据，工具调用减少能否转化成耗时减少未知。
- 标题里的跨档 21% 和表中同档比例不是同一对照集合。
- 缺少第三方复现。

**对工程的直接启发：**

1. 想让一个适配器跨推理档位工作，可以让同一批任务在各档分别采样，再平均各档损失。
2. 省 token 的奖励设计要看全对组里的归一化行为，否则高档位会被压到和低档位一样短。
3. 选检查点要在每一档做端到端评测，训练曲线不能代替。

一句话：Qwen4-35B-A3B-pi-adapted 让一个 LoRA 在 Pi 的三档推理上都省 token 而不明显掉分，但本地部署的关键在低比特底座挂 LoRA 这条未经验证的路径上，值得自己跑一组同 harness 对照再决定是否采用。

---

*觉得有启发的话，欢迎点赞、在看、转发。跟进最新 AI 前沿，关注我*
