---
month: 202612
week: 3
date: 2026-12-18
type: 动态解读
slug: Mistral5-NemoChonk
---

# 95B 总参、6.7B 激活的 Mistral 5 Nano 在 AA 智能指数上拿到 35.7，Flash 以 422B 拿到 40.4，几乎追平 DeepSeek V4.1 Flash 的 40.6；但编码 agent 指数落后，缓存价也更贵

你有没有过这种体验：想找一个能本地跑、又足够聪明的开源模型当 coding agent 的底座或子 agent，结果要么模型太大塞不进显存，要么塞得进但写代码不稳。Mistral 在 2026-12-17 发布了 Mistral 5 系列的预览版，官方叫 NemoChonk，分 Nano 和 Flash 两档，和 NVIDIA 的 Nemotron 团队联合预训练，由 Mistral 做后训练。**问题是：这两个模型的「每一参数更聪明」是不是也体现在 coding agent 任务上，按真实 agent 任务的 token 结构算，它到底比 DeepSeek 便宜还是贵。**

这篇看的是 [Mistral 发布页](https://mistral.ai/news/mistral-5/)、[Nano 模型卡](https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview)、[Flash 模型卡](https://huggingface.co/mistralai/NemoChonk-Flash-422B-A24B-Preview)和 [HN 讨论](https://news.ycombinator.com/item?id=50940325)（抓取时 1055 分、293 条评论）。看完我的感受是：**参数效率确实突出，Nano 对本地部署很有吸引力；但 Flash 在编码 agent 指数上比 DeepSeek V4.1 Flash 低约 6 分，在缓存命中率高的 agent 任务里，按官方价算 Flash 反而比 DeepSeek 贵。**

## 核心摘要

两个模型都是 MoE，1M token 上下文，支持文本和图像输入、文本输出，推理强度分 low、high、max 三档，默认 high。Nano 是 95.2B 总参、6.7B 激活，权重精度 MXFP4，模型卡写的运行硬件是 1 张 H100 或 H200；Flash 是 422.1B 总参、24.1B 激活，需要 8 张 H100、4 张 H200 或 2 张 B200/B300。两者都用 n4-v6 分词器（约 262k 词表）。架构上，Nano 是 72 个子层，Flash 是 92 个子层，都是 512 个路由专家（top-10）加一个共享专家，带 shortcut MoE、从头训练的多 token 预测，以及 GDP 线性注意力混合结构，用 Muon 优化器以 MXFP8 精度训练。

在 Artificial Analysis Intelligence Index v5.0.2 上，Flash（max）40.4，DeepSeek V4.1 Flash 1214（max）40.6，GLM-5.3 31.3，Amazon Ergo 38.0；Nano（max）35.7，高于 Inkling 2 Small 的 30.7、Qwen4 35B A3B（xhigh）的 24.7 和 Qwen3.8-Flash-Next 的 28.2。但在 Coding Agent Index v2.1 上，Flash 在 Mistral Vibe 里是 43.1，DeepSeek V4.1 Flash 1214 在 DeepSeek Harness 里是 49.0，GLM-5.3 在 OpenCode 里是 40.1；Nano 在 Vibe 里是 31.1，GLM-5.3-Flash 在同一 Vibe 里是 36.8。Mistral 自己的内部评测更乐观：用 200 个从训练中留出的已合并 PR 做成的可验证任务上，Flash 解决 77%，Mistral Large 4 是 60%，Devstral 2 是 6%；301 个多轮任务的内部基准上，Flash 比 Mistral Large 4 高 45 个百分点。

官方 API 价格：Flash 每百万 token 输入 0.21 美元、缓存输入 0.025 美元、输出 0.60 美元；Nano 输入 0.105 美元、缓存输入 0.0125 美元、输出 0.30 美元。许可证是 Mistral 5 Ecosystem Open-Weight License（修改版 MIT），做模型即服务，或年收入超过 10 亿美元的组织使用，需要和 Mistral 另签协议。

## 信息卡

- **标题**：Mistral 5. Nano and Flash
- **发布方**：Mistral AI，与 NVIDIA（Nemotron Coalition）合作
- **发布日期**：2026-12-17（预览版）
- **发布页**：[mistral.ai/news/mistral-5](https://mistral.ai/news/mistral-5/)
- **权重**：[Nano 95B-A7B](https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview)、[Flash 422B-A24B](https://huggingface.co/mistralai/NemoChonk-Flash-422B-A24B-Preview)
- **HN 讨论**：[news.ycombinator.com/item?id=50940325](https://news.ycombinator.com/item?id=50940325)
- **归档说明**：12 月 18 日全网热点聚合里 Byron 勾选的第 2 项，本仓库此前没有归档过

---

## 🎯 为什么这件事值得写

开源前沿模型这几个月越做越大，很多超过 1 万亿参数。Mistral 的卖点是把同等智能压进更小的总参数和激活参数里，方便在自有机房或 VPC 里部署。对个人开发者，更直接的问题是：Nano 能不能在一张消费级大显存卡或统一内存机器上跑起来，并且在 coding agent 里当得了主力或便宜的子 agent。

## 🏗️ 规格与部署

| 项目 | Mistral 5 Nano | Mistral 5 Flash |
| --- | --- | --- |
| 总参数 / 激活参数 | 95.2B / 6.7B | 422.1B / 24.1B |
| 上下文 | 1M token | 1M token |
| 精度 | MXFP4 | 模型卡未单列 |
| 官方硬件 | 1x H100 或 1x H200 | 8x H100、4x H200、2x B200 或 2x B300 |
| 推理强度 | low / high / max（默认 high） | low / high / max（默认 high） |
| API 价格（每百万 token） | 输入 0.105，缓存 0.0125，输出 0.30 美元 | 输入 0.21，缓存 0.025，输出 0.60 美元 |

推荐的推理路径是 Mistral 维护的 vLLM 分支，模型卡自己注明「这不是最快的实现，只是参考实现」。两个检查点都带 3 token 的 MTP 投机解码，启动参数里用 MTP 方式、投机 token 数设为 3，并指定 `--tokenizer-mode mistral`、`--reasoning-parser mistral`、`--tool-call-parser mistral`。Flash 的示例用 `--tensor-parallel-size 4`。推荐采样是 `temperature=1.0`、`top_p=1.0`、`min_p=0.005`。

## 🧪 关键数字

**AA Intelligence Index v5.0.2（Flash 对照）**

| 项目 | Flash 422.1B/24.1B | DeepSeek V4.1 Flash 1214 | GLM-5.3 | Amazon Ergo |
| --- | --- | --- | --- | --- |
| 总分 | 40.4 | 40.6 | 31.3 | 38.0 |
| Terminal-Bench 4.1 | 44.4 | 53.0 | 40.9 | 49.0 |
| FrontierCode 2.0-AA | 24.9 | 28.4 | 21.6 | 28.8 |
| CritPt v2 Hard | 53.5 | 42.0 | 33.5 | 38.0 |
| AA-Omniscience 准确率 | 36.7 | 38.8 | 32.3 | 34.0 |
| AA-Omniscience 不幻觉 | 54.9 | 35.8 | 61.1 | 77.4 |

**AA Intelligence Index v5.0.2（Nano 对照）**

| 项目 | Nano 95.2B/6.7B | Inkling 2 Small 594B/17B | Qwen4 35B A3B | Qwen3.8-Flash-Next 125B/6B |
| --- | --- | --- | --- | --- |
| 总分 | 35.7 | 30.7 | 24.7 | 28.2 |
| Terminal-Bench 4.1 | 32.8 | 13.6 | 21.2 | 24.2 |
| AA-Omniscience 准确率 | 19.7 | 33.8 | 18.9 | 23.5 |
| AA-Omniscience 不幻觉 | 82.4 | 73.3 | 79.6 | 53.2 |

**Coding Agent Index v2.1**

| 模型（harness） | 总分 | Terminal-Bench 4.1 | SWE-Atlas-QnA-AA | FrontierCode 2.0 |
| --- | --- | --- | --- | --- |
| Flash（Mistral Vibe） | 43.1 | 47.0 | 57.5 | 24.7 |
| DeepSeek V4.1 Flash 1214（DeepSeek Harness） | 49.0 | 54.0 | 63.4 | 29.5 |
| GLM-5.3（OpenCode） | 40.1 | 40.4 | 58.6 | 21.3 |
| Nano（Mistral Vibe） | 31.1 | 25.8 | 48.4 | 19.2 |
| GLM-5.3-Flash（Mistral Vibe） | 36.8 | 34.3 | 57.3 | 18.8 |

注意 Flash 那张表里三家用的 harness 不同，分数差里混着 harness 差异；Nano 和 GLM-5.3-Flash 是同一个 Vibe harness，更可比，Nano 低 5.7 分。

安全方面，发布页强调两个模型对恶意网络请求的拒绝率在开源前沿里最高，Flash 模型卡写的是在 StrongREJECT、JailbreakBench 和 AgentHarm 网络子集上拒绝率 97.7% 到 100%。在 AA Cyber Index v1（防御性任务）上，Nano 64.4，GLM-5.3-Flash 49.9；Flash 65.0，DeepSeek V4.1 Flash 1017 为 56.8。

## 🔬 社区反馈里值得记的几点

- **本地运行**：有人说 Nano 大部分权重原生就是 MXFP4，64GB 可用内存够跑未量化版本，并提到一个 59.1GB 的 GGUF。有人在 64GB DDR4 加 16GB 显存的机器上用原生权重、128k 上下文跑起来，提示处理约 500 token/s，生成约 30 token/s。另有人做了 gufo 扩展，用 MTP3 投机解码达到 40 到 48 token/s。这些都是个人报告，没有统一测试条件。
- **llama.cpp 版本坑**：有人提醒，llama.cpp 对 `nemochonk` 架构的支持（PR #35028）在 12 月 17 日 22:02 UTC（北京时间 12 月 18 日 06:02）才合并，晚于当时最新的 tagged release，旧版本会报 `unknown model architecture: 'nemochonk'`，在下一个正式版本出来前要从 master 编译。
- **价格与缓存**：有人指出，编码任务里缓存命中价格是主要成本之一，Nano 的缓存价 0.0125 美元大约是 DeepSeek 非高峰价的 4 倍、高峰价的 2 倍（这是评论者的说法）。另一位评论者拿一个真实 agent 任务的 token 结构（总计约 1349.6 万 token，约 94% 缓存命中：未缓存输入 848,752，缓存输入 12,553,664，输出 93,725）按官方价折算：Nano 0.2742 美元，Flash 0.5483 美元，DeepSeek V4.1 Flash 1017 为 0.4550 美元。这只是按同一 token 结构换算价格，没有实际分别跑任务。
- **第三方小测试**：一位做数据分析测验的评论者说 Flash 在他们的 43 题测验里答对 41 题，整套只花 0.40 美元，并认为这是 Mistral 相比两个月前的 Mistral Large 4 的巨大进步。
- **许可证**：有人指出按收入而不是利润设门槛，对大公司不友好；也有人认为年收入 10 亿美元以上的公司负担得起。

## 🧭 对 Byron：中转站、DSH、本地模型、路由降本

1. **API 上别只看单价。** 你的 coding agent 会话缓存命中率通常很高，按上面那个 94% 缓存命中的例子，Flash 比 DeepSeek V4.1 Flash 贵约 20%，Nano 便宜约 40%。如果你的中转站上架了这两个模型，先拿自己会话的缓存比例算一遍，再决定要不要换。
2. **编码 agent 能力以 Coding Agent Index 为准。** 综合智能指数接近，不代表在 harness 里写代码一样好。Flash 在编码 agent 指数上 43.1，低于 DeepSeek 的 49.0；Nano 31.1，低于同一 harness 的 GLM-5.3-Flash 36.8。要替换主力模型，先用自己的任务集做配对测试。
3. **Nano 适合当便宜的子 agent 或本地模型。** 它激活参数只有 6.7B，本地 64GB 内存级别的机器有人跑起来了。可以考虑让它做摘要、分类、检索结果筛选这类子任务，主任务仍交给更强的模型。
4. **接进 harness 时注意解析器。** vLLM 启动要指定 Mistral 的 reasoning 和 tool-call 解析器，并且显式传 `reasoning_effort`。如果通过 OpenAI 兼容接口接进 Pi 或 DSH，要确认工具调用格式被正确解析，否则会出现工具调用变成普通文本的问题。
5. **本地用 llama.cpp 要确认版本。** 需要包含 `nemochonk` 架构支持的构建。
6. **许可证对个人使用没有影响**，门槛只针对模型即服务和年收入超过 10 亿美元的组织。

## 🤔 我的判断

**定位：** 参数效率很高的开源 MoE 预览版，综合能力接近 DeepSeek V4.1 Flash，编码 agent 能力略逊，本地部署友好。

**亮点：**

- Nano 用 6.7B 激活参数在 AA 智能指数上拿到 35.7，超过参数更大的几个对照。
- Flash 在 CritPt v2 Hard 和防御性网络安全指数上领先对照。
- 1M 上下文、图像输入、三档推理强度，适合长文档和 agent 会话。
- 官方价格低，Nano 在缓存命中高的任务里按例子折算比 DeepSeek 便宜。

**问题与局限：**

- 是预览版，官方写明后续还会改进。
- Coding Agent Index 上 Flash 和 Nano 都落后于各自的主要对照。
- Flash 的编码 agent 对照用了不同 harness，不能完全归因于模型。
- 内部基准（200 个 PR、301 个多轮任务）没有公开数据，无法复现。
- 推荐推理路径是 Mistral 自己的 vLLM 分支，其他推理引擎的支持还在补齐。

**对工程的直接启发：**

1. 选模型先看和自己任务同类的 agent 指数，再看综合指数。
2. 算成本按自己会话的缓存比例折算，不看单价。
3. 新模型刚发布时，先确认推理引擎和 harness 的解析器支持，再做评测。

一句话：Mistral 5 把开源模型的参数效率推高了一截，Nano 值得拿来做本地或廉价子 agent 的候选，Flash 要替代 DeepSeek 当主力 coding 模型，还得先在自己的任务和缓存结构上算账、做对照。

---

*觉得有启发的话，欢迎点赞、在看、转发。跟进最新 AI 前沿，关注我*
