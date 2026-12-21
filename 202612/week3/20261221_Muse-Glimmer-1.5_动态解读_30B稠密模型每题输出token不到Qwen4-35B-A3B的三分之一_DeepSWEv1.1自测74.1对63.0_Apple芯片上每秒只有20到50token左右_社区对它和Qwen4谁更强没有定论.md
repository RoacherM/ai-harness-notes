---
month: 202612
week: 3
date: 2026-12-21
type: 动态解读
slug: Muse-Glimmer-1.5
---

# 30B 稠密模型每题只用 Qwen4-35B-A3B 不到三分之一的输出 token：Muse Glimmer 1.5 在 Meta 自测里 DeepSWE v1.1 拿到 74.1 对 63.0，但 Apple 芯片上生成速度只有每秒 20 到 50 token 左右，社区对它和 Qwen4 谁更强也没有定论

你有没有遇到过这种情况：本地模型每秒能吐很多 token，但一道题要想很久、绕很多步，最后总耗时反而更长。Meta 在 12 月 18 日发布的 Muse Glimmer 1.5 走的是另一条路：30B 稠密模型，每个 token 都要读全部权重，单 token 速度不如 3B 激活的 MoE，但它声称推理更短、工具调用更少。**问题是：省下来的 token 能不能抵消稠密模型的速度劣势，以及官方基准上的领先在社区实测里站不站得住。**

这篇看的是 [Meta 模型页](https://dev.meta.ai/models/muse-glimmer)、[Meta 研究博客](https://research.meta.ai/blog/muse-glimmer-1-5)、[HF 模型卡](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B)、[上手指南](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B/blob/main/GETTING_STARTED.md)、[Unsloth 运行指南](https://unsloth.ai/docs/models/muse-glimmer)、[HN 讨论](https://news.ycombinator.com/item?id=50957517)（抓取时 769 分、245 条评论），以及 HF 上 Meta 和 Unsloth 仓库的社区讨论。看完我的感受是：**官方数据里它在 agent 和编码基准上确实全面领先同级开源模型，而且输出 token 明显更少；但这些分数是 Meta 自测、且 Glimmer 1.5 用的是 xhigh 档。第三方在 RTX 3090 上的对照显示 high 档两者打平、Qwen4 快一倍以上，Apple 芯片上的用户则普遍反映它慢，只是解题过程更短、更聚焦。**

## 核心摘要

Muse Glimmer 1.5 是 Meta Superintelligence Labs 发布的 30B 级稠密多模态模型，Apache 2.0 协议，总参数约 29.6B（含视觉编码器）。语言模型是 52 层稠密 Transformer，注意力按「局部、局部、局部、全局」循环，滑动窗口 2048，32 个查询头配 2 个 KV 头；视觉部分是约 1.8B 参数的 ViT-G/14，支持图片和视频输入，每张图最多 4096 个视觉 token；上下文 1M 以上。推理档位有 low、medium、high、xhigh，默认 xhigh。它延续 1.0 的架构，新增视频输入，上下文从 131,072 扩到 1,048,576。

官方同时发布 BF16 权重、两种量化感知蒸馏（QAD）的 4 位权重（INT4 和 NVFP4）、约 2.8B 参数的 DFlash-2 投机解码草稿模型，以及本地推理引擎 muse-inference。Meta 的基准表里，Glimmer 1.5（xhigh）在 AA-Briefcase v1.1 Elo 拿到 1547，Qwen4-35B-A3B（xhigh）是 1485；AutomationBench-AA 65.0 对 57.9；DeepSWE v1.1 74.1 对 63.0；Terminal-Bench 4.1-AA 34.9 对 21.2。AA 智能指数里每个任务的输出 token，Glimmer 1.5 是 66.2K，Qwen4-35B-A3B 是 205.1K。

## 信息卡

- **模型**：Muse Glimmer 1.5（30B 稠密多模态）
- **发布方**：Meta Superintelligence Labs
- **发布日期**：Meta 研究博客标注 2026-12-18；HF 仓库创建于 2026-12-11 05:32（台北时间），最后更新 2026-12-19 05:19（台北时间）；HN 帖发布于 2026-12-19 05:24（台北时间）
- **协议**：Apache 2.0
- **链接**：[dev.meta.ai 模型页](https://dev.meta.ai/models/muse-glimmer) · [研究博客](https://research.meta.ai/blog/muse-glimmer-1-5) · [HF 权重](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B) · [Unsloth GGUF](https://huggingface.co/unsloth/Muse-Glimmer-1.5-30B-GGUF) · [HN 讨论](https://news.ycombinator.com/item?id=50957517)
- **归档说明**：12 月 21 日全网热点聚合里 Byron 勾选的一项，本仓库此前没有这篇的笔记

---

## 🏗️ 架构与输入方式

| 项目 | 数值 |
| --- | --- |
| 总参数 | 约 29.6B（含视觉编码器） |
| 层数 / 隐藏维度 | 52 / 6656 |
| 注意力模式 | [局部, 局部, 局部, 全局] 循环，13 层全局、39 层滑动窗口 |
| 滑动窗口 | 2048 |
| 注意力头（Q / KV） | 32 / 2（GQA 16:1），头维度 128，带门控注意力 |
| FFN | SwiGLU，中间维度 19,968 |
| 位置编码 | RoPE（θ = 500,000），只用于局部层 |
| 视觉编码器 | 约 1.8B ViT-G/14，50 层，宽度 1536，patch 14 |
| 词表 | 202,048（200,000 BPE + 2,048 特殊 token） |
| 上下文 | 1M+ |
| 输入 / 输出 | 文本、图片、视频输入，文本输出 |
| 知识截止 | 2026-02-28 |

**看屏与工具调用：** 模型页写的是它能分析屏幕内容，并用连接的工具采取行动。Unsloth 的说明举例是把一段 bug 的录屏和代码一起给它，让它写复现测试。推理档位通过请求参数 reasoning_effort 或 chat_template_kwargs 设置，推荐采样 temperature 1.0、top_p 0.95、top_k 64，编码和 agent 任务建议 high 或 xhigh。Meta 博客的演示里有一段在 MacBook Pro（M5 Max，64 GB）上断网、通过 muse-inference 和 Pi 本地运行的录屏。

**KV cache 设计：** 只有 13 层全局注意力的 KV 随上下文增长，39 层滑动窗口层的 KV 上限固定在 2048 token。Unsloth 文档估算，FP16 KV 下 1M 上下文的全局层 KV 约 13 GiB，128K 约 1.6 GiB；Unsloth 仓库讨论里有人按 llama.cpp 的滑动窗口环形缓冲算出每个 token 的 KV 占用：f16 为 13.00 KiB，q8_0 为 6.91 KiB，q4_0 为 3.66 KiB。这是它能在 24 GB 显卡上开很长上下文的原因。

## 📦 本地部署门槛

| 产物 | 格式 | 大小（模型 + 草稿模型） | 适用 |
| --- | --- | --- | --- |
| Muse-Glimmer-1.5-30B-GGUF（草稿模型已打包） | GGUF（Q4_K + mmproj） | 17.4 GB + 1.9 GB | llama.cpp 推荐，Apple Silicon、CPU、AMD/Intel、Blackwell 之前的 NVIDIA |
| Muse-Glimmer-1.5-30B-NVFP4 | NVIDIA ModelOpt | 17.4 GB + 1.9 GB | Blackwell 上的 SGLang / vLLM |
| Muse-Glimmer-1.5-30B-INT4 | 打包 INT4 safetensors | 16.0 GB + 1.8 GB | 给引擎作者和自定义转换用，标准引擎不直接加载 |
| Muse-Glimmer-1.5-30B | BF16 | 59.6 GB + 5.5 GB | 全精度参考 |

Meta 博客给出的内存口径：权重加 1M KV cache，INT4 约 22.1 GiB，NVFP4 约 21.8 GiB，不含约 2.5 到 3.5 GiB 的运行时和激活缓冲；24 GiB 显卡能放 512K 上下文，或把视觉编码器放到 CPU 后放 1M；32 GB 内存配合 4 位 KV cache 足够 1M 上下文。相对 BF16 的平均精度损失，NVFP4 为 1.3%，INT4 为 2.0%。

**Unsloth 量化档位与内存建议（文本对话口径）：**

| 量化 | 文件大小 | 建议内存（RAM + VRAM 或 Mac 统一内存） |
| --- | --- | --- |
| UD-IQ2_XXS | 10.74 GB | 12 GB 以上 |
| UD-Q2_K_XL | 12.44 GB | 14 GB 以上 |
| UD-Q3_K_XL | 14.12 GB | 16 GB 以上 |
| UD-Q4_K_XL | 15.69 GB | 17 GB 以上 |
| NVFP4 | 16.36 GB | 17 GB 以上 |
| UD-Q5_K_XL | 21.78 GB | 24 GB 以上 |
| UD-Q6_K_XL | 26.25 GB | 28 GB 以上 |
| Q8_0 | 29.61 GB | 32 GB 以上 |
| BF16 | 55.73 GB | 58 GB 以上 |

视觉投影文件 mmproj 另有 BF16 3.85 GB、Q8_0 2.06 GB、Q4_K_M 1.66 GB 三档；DFlash 草稿模型 Q4_K_M 为 1.88 GB。Unsloth 说 UD-Q4_K_XL 是从 Meta 的 INT4 QAT 权重直接转换的，99.90% 的权重与训练值一致，Meta 自己的 GGUF 是 96.59%；除 NVFP4 和 UD-Q4_K_XL 外，其余档位是从 BF16 用 UD 3.1 量化的。

**官方速度（batch size 1，解码使用 DFlash2）：**

| 设备 | 解码 tok/s（128 token 输入到 128K 输入） | 预填充 tok/s 峰值 |
| --- | --- | --- |
| RTX 5090（NVFP4） | 258.6 到 162.1 | 12.9K（2K 输入） |
| RTX 5090（INT4） | 271.8 到 182.7 | 9.7K（2K 输入） |
| Apple M5 Max | 55.6 到 45.8 | 1.5K（512 输入） |

M5 Max 上目标模型每步验证 8 个 token，其他设备验证 16 个。Unsloth 称在 RTX 5090 上用 Unsloth Desktop 跑 UD-Q4_K_XL 可达每秒 200 到 300 token。

**引擎支持尚不完整：** 上手指南写明，在上游引擎原生支持落地之前，需要参考 llama.cpp 的 PR #35153（视觉与视频）和 #35154（混合滑动窗口 KV cache）、SGLang 的 PR #59492、vLLM 的 PR #75696，并且「在上游改动落地前不要期待最佳速度」。

## 🧪 官方基准与自测口径

| 基准 | Glimmer 1.5（xhigh） | Glimmer 1.0（high） | Inkling 2 Mini（xhigh） | Qwen3.8-27B（xhigh） | Qwen4-35B-A3B（xhigh） |
| --- | --- | --- | --- | --- | --- |
| AA 智能指数 v5.0.2 | 34 | 6 | 20 | 20 | 25 |
| 每任务输出 token（AA） | 66.2K | 26.1K | 151.8K | 110.0K | 205.1K |
| AA-Briefcase v1.1 Elo | 1547 | 480 | 1263 | 1391 | 1485 |
| AutomationBench-AA | 65.0 | 6.8 | 41.8 | 48.2 | 57.9 |
| Agents' Last Exam v1.1 | 39.7 | 13.2 | 20.7 | 24.8 | 28.9 |
| DeepSWE v1.1（mini_swe_agent_v2） | 74.1 | 4.4 | 48.2 | 49.1 | 63.0 |
| Terminal-Bench 4.1-AA | 34.9 | 0.5 | 5.6 | 5.6 | 21.2 |
| OSWorld v2.1 | 32.1 | 1.9 | 10.0 | 22.4 | 17.2 |
| ScreenSpot Pro 原始 / 带 Python | 72.6 / 83.9 | 60.4 / 53.7 | 76.5 / 87.7 | 60.2 / 43.3 | 70.0 / 71.4 |
| AA-Omniscience v1.1 | −5.9 | −32.0 | −9.0 | −6.0 | 2.0 |

**口径注意：**

- 这是 Meta 自己发布的表，模型卡说更多评测细节见其报告，我没有找到该报告里的 harness、采样次数和置信区间。
- Glimmer 1.5 与三个同级对照都用 xhigh，但 Glimmer 1.0 用的是 high，所以 1.0 到 1.5 的跃升（例如 DeepSWE 4.4 到 74.1）包含了档位差异。
- 表里不是每一项都领先：ScreenSpot Pro 两项都是 Inkling 2 Mini 最高，AA-Omniscience 是 Qwen4-35B-A3B 最高（2.0 对 −5.9），后者衡量的是事实知识与幻觉。

## 💬 社区实测：速度、质量和踩坑

**第三方同卡对照。** AI BENCHY 在一张 RTX 3090 上对两者做了 23 个测试、每项 3 次的对照（[文章](https://aibenchy.com/articles/qwen4-vs-muse-glimmer-1-5-rtx-3090/)，2026-12-19）：high 档 Qwen4 得分 9.33，Muse 9.31，差距在噪声内；但平均响应时间 Qwen4 为 32.2 秒，Muse 为 84.8 秒，生成速度约 135 对 86 tok/s。xhigh 档 Qwen4 为 9.32，Muse 降到 8.62；low 档反过来，Muse 8.35、6.7 秒，Qwen4 7.97、20.2 秒。Muse 在 high 档有 2 次、xhigh 档有 3 次在一道难题上超过 16 分钟上限被判失败。作者也说明，早先一次用 llama.cpp 默认采样的 Muse 运行里 xhigh 高于 high，和这次相反，所以 xhigh 的差距只能说明 Muse 不够稳定。这套测试偏问答和解谜，不是长程编码 agent。

**NVIDIA 显卡上的速度：**

- RTX 4090 用户用 Meta 官方 INT4 GGUF 和 DFlash，预填充约 3k tok/s，生成 75 到 90 tok/s，开 524k 上下文仍全部在 GPU 上，剩近 2 GB 显存。
- 另一位 4090 用户报告代码生成 159 tok/s、代码编辑 136、散文 81、120K 上下文检索 105，预填充 2565 tok/s。
- 3090 用户报告约 70 到 85 tok/s；有人提醒 DFlash 草稿长度 15 在长上下文会明显失效，自己测下来 4 到 10 更合适。
- RTX 6000 Pro 上 NVFP4 三路并发每路约 35 tok/s。

**Apple 芯片上的速度：**

- M1 Max 用户用 mlx-dspark 加 4 位 MLX 权重和官方 DFlash 草稿模型，速度大约翻倍，但仍只有每秒 20 token 左右；同一位用户说 Qwen4 35B 在 Splash 上前 32K 左右能到每秒 80 token。
- 一位用户在 M4 Pro Mac mini 上用 mlx-lm 测预填充，加速后约 160 tok/s，评价是「仍然慢」。
- M5 MacBook Air 32 GB 用户对比写小游戏：Qwen4 生成速度是 Muse 的 2 倍（40 tok/s），但 Qwen4 第一版之后又来回改了 4 小时并陷入循环，Muse 用 30 分钟修好，结论是 Muse 出 token 慢但完成任务更快。

**DGX Spark 上的长上下文：** 一位用户在 llama.cpp 上测 INT4 单流约 51 tok/s；把五个事实藏进 1,035,880 token 的提示里，模型全部找到，但读取花了 44.7 分钟。BF16 只有 4.2 tok/s。

**质量评价分歧明显：**

- 正面：多位用户说它写得比 Qwen 好、更简洁、更聚焦；有人在自建的 Ada/SPARK 形式化验证评测上拿到 25 题中 24 题（96%），Qwen4-35B-A3B 为 21/25（84%）；一位 RTX 4090 用户说自己拿它和 Qwen4 对比后表现更好，已作为本地默认。
- 打平：有用户在自己的编码测试里两者都是 53% 通过，认为编码上两者相当，但 Muse 慢很多；3090 用户说代码质量相近，Muse 默认档位用大约一半的推理 token 完成同样或更多工作。
- 负面：有人用一天后认为它「benchmaxed」，Qwen4 一两轮完成的任务它要五六轮；有人在 M4 Max 36 GB 上做财务记录分类，没能超过 LiteRT-LM 的 Qwen4-35B-A3B；有人说它玩 Codenames 当提示者时排名低于 Qwen4；图片转 HTML 的评测作者认为比 1.0 进步很大，但仍属「勉强可用」。

**踩坑：**

- LM Studio 加载时会报 Jinja 模板解析错误，HF 讨论里有人给出改模板的办法，Unsloth 认为是 LM Studio 引擎的问题，主线 llama.cpp 和 Unsloth Desktop 正常。
- 有用户反映 muse-inference 的三行安装命令在自己机器上要额外设置 GLIBC 环境变量才能运行。
- 在 DGX Spark 上用 llama.cpp 做屏幕操作时，按截图像素给坐标会偏（8 个小网页任务只对 2 个），改成 0 到 1000 的坐标后 8 个全对；vLLM 下按像素给坐标 8 个对 7 个。
- RX 7900 XTX 用户观察到滑动窗口有时会让提示缓存检查点失效，导致长提示被完整重新处理。
- V100 用户提到 reasoning_effort 在 llama.cpp 中生效，默认 xhigh 会想很多，low 档仍然会输出几百字符的推理。

## ⚖️ 稠密 30B 和 MoE 35B-A3B 的取舍

| 维度 | Muse Glimmer 1.5 | Qwen4-35B-A3B |
| --- | --- | --- |
| 结构 | 稠密，每 token 读约 30B 权重 | MoE，35B 总参、3B 激活，另有 20B n-gram 嵌入 |
| 4 位权重体积 | 约 15.7 到 17.4 GB | 底座 Q4_K GGUF 约 32.9 GB（含 n-gram 表） |
| 长上下文 KV | 只有 13 层全局注意力增长 | Qwen 官方称混合线性与稀疏注意力降低缓存占用 |
| 单 token 速度 | Apple 芯片上明显慢 | 社区普遍认为快得多 |
| 每题 token | AA 口径 66.2K 对 205.1K | 更多 |
| 事实知识 | AA-Omniscience −5.9 | 2.0 |

稠密模型的速度劣势在内存带宽受限的设备上更明显，Apple 芯片用户的反馈集中在这一点。但每题 token 少，意味着墙钟时间不一定更长，社区里两种结论都有：3090 上的第三方测试是 Qwen4 更快，M5 笔电和 Strix Halo 上有用户认为 Muse 完成任务更快。

## 🧭 对 Byron：Mac mini、Herdr + Pi、同 harness 对照

1. **先确认 Mac mini 的内存和芯片。** 4 位权重加 mmproj 和草稿模型大约 19 到 21 GB，再加 KV cache。32 GB 统一内存可以跑 4 位，但要给系统和 Herdr 里的其他会话留空间；更小的内存需要 3 位或 2 位量化，而低比特档的质量没有官方 agent 评测。
2. **Apple 芯片上不要期待高生成速度。** 官方 M5 Max 解码约 46 到 56 tok/s，社区在 M1 Max 上约 20 tok/s，M4 Pro Mac mini 的预填充约 160 tok/s。你的 Mac mini 如果是 M4 系列的基础款，速度大概率低于这些数字，这一点未经验证。
3. **比较时看每题总耗时和总 token，不看 tok/s。** 它的卖点是少想、少调工具。建议在同一个 Pi 版本下，用你自己的编码任务，分别跑 Qwen4-35B-A3B（可加今天另一篇的 Pi 适配器）和 Muse Glimmer 1.5，在 low、high 两档各跑 3 次，记录完成情况、输出 token、工具调用次数和墙钟时间。
4. **档位别用默认 xhigh。** 默认是 xhigh，第三方测试里 Muse 在 xhigh 反而掉分且更慢，high 档两者打平，low 档 Muse 又快又好。可以先从 high 开始。
5. **Pi 接入可用，但要看引擎。** Meta 演示了 muse-inference 加 Pi 的本地流程；llama.cpp 的 1.5 视觉和混合 KV cache 支持依赖尚未合并的 PR，文本用途受影响较小。LM Studio 目前有模板解析问题。
6. **适合的场景。** 如果你关心本地模型在长程任务里的循环、啰嗦和 token 浪费，Muse 的简洁风格值得一试；如果你更看重响应速度或事实问答，Qwen4 更合适。

## 🤔 我的判断

**定位：** 一个以「更少 token 完成 agent 任务」为主打的本地稠密多模态模型，官方基准领先明显，但实际体验高度依赖硬件和解码引擎。

**亮点：**

- 官方表中 agent 和编码基准全面高于 Qwen4-35B-A3B，且每任务输出 token 不到其三分之一。
- KV cache 设计让 24 GB 显卡也能开几十万 token 上下文，社区有 524k 全在 GPU 的实测。
- Apache 2.0，官方提供 QAD 4 位权重和 DFlash-2 草稿模型。
- 支持图片和视频输入，Pi 本地接入有官方演示。

**问题与局限：**

- 基准为 Meta 自测，1.0 对照用的是 high 档。
- 上游引擎支持尚未完全落地。
- Apple 芯片上生成和预填充都慢。
- 社区对编码质量是否优于 Qwen4 没有共识，事实知识项落后于 Qwen4。
- xhigh 默认档位在第三方测试中表现不稳定。

**对工程的直接启发：**

1. 本地模型选型要同时记录 tok/s、每题 token 和墙钟时间。
2. 默认推理档位不一定是最佳档位，要逐档测。
3. 新模型发布初期，引擎版本和模板兼容性会显著影响结果。

一句话：Muse Glimmer 1.5 用更少的 token 换来官方基准上的领先，但在 Apple 芯片上速度吃亏，是否值得替换 Qwen4，要在同一套 Pi 配置下按每题总耗时来判断。

---

*觉得有启发的话，欢迎点赞、在看、转发。跟进最新 AI 前沿，关注我*
