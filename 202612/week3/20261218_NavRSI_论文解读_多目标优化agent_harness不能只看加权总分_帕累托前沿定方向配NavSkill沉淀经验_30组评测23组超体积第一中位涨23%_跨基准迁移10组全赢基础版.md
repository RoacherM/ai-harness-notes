---
month: 202612
week: 3
date: 2026-12-18
type: 论文解读
slug: NavRSI
---

# 多目标优化 agent harness 不能只看加权总分：用帕累托前沿动态定方向，配 NavSkill 沉淀按目标拆开的修改经验，在四个基准五个底座模型上 30 组评测拿了 23 组超体积第一，中位领先最强基线 23%，Terminal-Bench 上 Qwen3.8-27B 超体积直接翻倍，跨基准零优化迁移 10 组全赢基础版

你有没有过这种体验：给一个 coding agent 或工具调用 agent 做自动 harness 优化，本来想同时把任务完成率、安全防护、token 消耗和工具调用次数一起拉上去，结果跑了几轮以后，安全确实拉满到 100%，但 token 翻了一倍；或者为了省调用次数，工具被一刀切卡死，任务成功率直接腰斩。行业里这叫多目标 Agent RSI（Recursive Self-Improvement of Agent Harnesses）。现有做法基本分两派：要么把几个目标按固定权重合成一个标量奖励去搜，要么等搜完再做一次事后帕累托筛选。**问题是：当目标互相打架时，现有 Agent RSI 到底能不能选对每一轮该改哪个方向？选对方向以后，提议模型又能不能改出不拆东墙补西墙的 harness？**

这篇 **NavRSI: Navigating Multi-Objective Recursive Self-Improvement of Agent Harnesses** 来自 UCSB AI Group 的九位作者（Chengzhi Liu、Zhuo Liu、Yichen Guo 等，通讯/团队负责人 Xin Eric Wang）。作者先用一组诊断实验把两个瓶颈拆开，再提出闭环框架 NavRSI：用动态演化的帕累托前沿决定「往哪改」，用轻量级自然语言技能库 NavSkill 沉淀成功与失败轨迹决定「怎么改」。看完我的感受是：**它最值钱的地方不是又发明了一个更复杂的搜索算法，而是把多目标 harness 优化里最常见的两种浪费（路径依赖和重复踩坑）用极轻的机制接住了，而且实打实证明了安全与低成本并不天然互斥。**

## 核心摘要

NavRSI 面向固定底座模型、固定工具集与固定执行流下的五类可编程 harness hooks（系统提示、上下文处理、工具前检查、工具后处理、最终回答修订），解决多目标 Agent RSI 中「目标顾此失彼」与「修改可靠性低」两大问题。作者的诊断表明，现有方法在多目标下容易忽略弱项（四目标下工具调用成本几乎不被优化，三目标下效用甚至较初始 harness 跌去 50%），即便明确指定目标维度，提议修改也只有 59% 能真正提升该目标，安全维度更是低至 17%。NavRSI 在每轮迭代中先基于当前存档的帕累托前沿计算独占超体积贡献，分配利用（针对高贡献点的最弱目标）与探索（填补前沿稀疏权衡区）两类优化方向；再由独立会话基于历史代码、分数与执行轨迹（含筛选阶段被淘汰的失败候选）更新自然语言技能库 NavSkill，按目标记录有效机制、踩坑教训与可验证假设，指导提议模型做定向 hook 修改，并经配对小样本 pilot 筛选后再全量评测入库。在 AgentDyn、DTAP（Finance、Telecom、OS-Filesystem）、Terminal-Bench 2.0 和 SWE-bench Verified 四个基准、五个底座模型（Qwen3.5-9B、Qwen3.8-27B、DeepSeek-V4.1-Flash、Gemini-3.8-Flash、Gemini-4-Argon）的同预算评测中，NavRSI 在 30 组设定里有 23 组取得最高测试帕累托超体积（相对最强基线中位提升 23%，L2 综合分中位提升 3%），在 Terminal-Bench 2.0 与 SWE-bench 之间的 10 组零额外搜索跨基准迁移中全部超过目标基准最佳基础 harness，并在 9 组中拿到最高综合分。

## 论文信息

- **标题**：NavRSI: Navigating Multi-Objective Recursive Self-Improvement of Agent Harnesses
- **作者**：Chengzhi Liu, Zhuo Liu, Yichen Guo, Yanqing Liu, Yuxiang Lai, Zhen Zhang, Xin Yu, Yuzhe Yang, Xin Eric Wang
- **机构**：UCSB AI Group
- **链接**：[arXiv:2612.25663](https://arxiv.org/abs/2612.25663) · [GitHub](https://github.com/UCSB-AI/NavRSI) · [项目主页](https://navrsi.github.io/)（2026-12-16 发布）

---

## 🎯 为什么这件事值得写

单目标 harness 自进化在 2026 年已经跑出不少亮眼数字，比如 Meta-Harness 和 EvoSafe 都能在不改权重的情况下把基准分抬高一截。但一进真实部署，几乎没有团队只关心完成率：线上同时要防间接提示注入、压 token 账单、控工具调用步数。

论文开篇用两个实证问题把痛点钉得很死：

1. **RQ1（方向选不对）**：固定权重搜索容易只盯着好提分的维度猛冲，事后帕累托筛选又在搜索过程中完全不给反馈。结果在代表性案例里，四目标下工具调用成本几乎纹丝不动，三目标下任务效用甚至比初始 harness 掉了 50%。
2. **RQ2（改了也不生效）**：就算人为把目标维度直接喂给提议模型，生成的修改里也只有 59% 真能拉高目标指标；放到安全维度，这个命中率直接掉到 17%。原因在于同一个 hook 改动经常牵一发而动全身，比如加一个 LLM 注入检测器，安全拉满了，token 成本立刻翻倍。

把「往哪搜」和「怎么改」拆成两个独立瓶颈，正是这篇工作能站住脚的前提。

## 🏗️ 机制：帕累托前沿导航 + NavSkill 闭环

NavRSI 把可优化空间严格框在五个编程 hook 里，底座模型 $M$、工具集 $\mathcal{T}$、状态流 $\Phi$ 和评测器全部锁死：

$$
\mathcal{H} = \big(\mathcal{T},\,\Phi,\,h_{\mathrm{sys}},\,h_{\mathrm{ctx}},\,h_{\mathrm{pre}},\,h_{\mathrm{post}},\,h_{\mathrm{fin}}\big)
$$

五个 hook 分别对应首次调用前的系统提示修改（$h_{\mathrm{sys}}$）、每次调用前的上下文裁剪或整理（$h_{\mathrm{ctx}}$）、工具执行前拦截/改写（$h_{\mathrm{pre}}$）、工具返回后清洗（$h_{\mathrm{post}}$）和最终答复修订（$h_{\mathrm{fin}}$）。

每一轮搜索 $t = 1, \ldots, R$ 走四步闭环：

1. **前沿感知的方向选择（Where to improve）**：先根据初始 harness 集合 $\mathcal{B}$ 固定各目标的 $[0,1]$ 归一化区间（避免搜索过程中尺子漂移），计算当前存档 $\mathcal{A}_t$ 的非支配帕累托前沿 $\mathcal{F}_t$ 及各点的独占超体积贡献 $\Delta\operatorname{HV}(\mathcal{H}, \mathcal{F}_t)$。每轮分配 $S$ 个槽位，分两类角色：
   - **利用（exploit）**：挑独占超体积贡献大的父 harness，专攻它最弱的目标维度，同时给出非目标维度的可接受回退容忍度 $\epsilon_{t,s}$；
   - **探索（explore）**：瞄准前沿上覆盖稀疏的权衡区间，补齐空白带。
2. **NavSkill 经验蒸馏（How to improve）**：不把冗长的原始代码和日志直接塞给提议模型，而是由一个独立 LLM 会话结合历史全部实验记录 $\mathcal{E}_{<t}$（刻意保留 pilot 阶段被淘汰的失败候选）和本轮选定方向 $\mathcal{G}_t$，迭代更新自然语言技能库 $\Psi_t$。里面按目标维度记录当前瓶颈、带量化证据的有效/无效 hook 机制、保留与放弃决策，以及下一步可验证假设。
3. **配对 Pilot 筛选**：每个槽位生成 $N_v$ 个变体，在从搜索集随机抽出的 $N_p$ 条 pilot 任务上与父 harness 做配对评测，按目标维度平均归一化增益 $I(\mathcal{H}')$ 选出槽位胜者，避免把全量评测预算浪费在明显失效的改动上。
4. **全量入库与防过拟合冻结**：槽位胜者跑完完整搜索集 $\mathcal{D}_{\mathrm{search}}$ 后并入存档更新前沿。全部 $R$ 轮结束后，对最终搜索前沿在独立验证集 $\mathcal{D}_{\mathrm{val}}$ 上重测并冻结验证前沿，最后才在完全隔离的测试集 $\mathcal{D}_{\mathrm{test}}$ 上一次性评测。

## 🧪 关键证据与主结果

实验覆盖 4 个基准（安全类：AgentDyn、DTAP 三领域；长程任务类：Terminal-Bench 2.0 全部 84 条纯文本题、SWE-bench Verified）与 5 个底座模型（Qwen3.5-9B、Qwen3.8-27B、DeepSeek-V4.1-Flash、Gemini-3.8-Flash、Gemini-4-Argon），所有方法统一用 Claude Code（Claude Opus 5.5）作为提议模型并在匹配优化 token 预算下对比 Base Harness、Independent Best-of-N、Meta-Harness 和 EvoSafe。

几个最硬的数字：

| 基准 / 维度 | 关键表现（测试集） | 对照与说明 |
| --- | --- | --- |
| **帕累托超体积（HV）** | 30 组设定中 **23 组第一**，相对最强基线**中位提升 23%** | 对比单一最优 harness 的 L2 综合分仅中位高 3%，说明优势主要在整条权衡前沿 |
| **Terminal-Bench 2.0** | Qwen3.8-27B 上 **HV 达到最强基线的 2 倍**；Qwen3.5-9B 效用从 Base 0.18 提到 **0.35**（O: 0.96 → 1.16） | Qwen3.8-27B 工具成本分 $c_2$ 拉到 0.68（Meta-Harness 仅 0.33），综合分 1.29 对 1.10 |
| **AgentDyn（四目标）** | 五个模型安全 $S$ 全达 **1.00**，且综合分全部第一（Qwen3.5-9B: 1.50 vs Meta-Harness 1.40；Gemini-4-Argon: 1.60 vs 1.56） | Qwen3.5-9B 在 $S=1.00$ 下同时把效用拉到 0.89、$c_1$ 拉到 0.58、$c_2$ 拉到 0.34 |
| **DTAP（三领域均值）** | 五个模型综合分全部第一（Qwen3.5-9B 1.44、Qwen3.8-27B 1.60、DeepSeek 1.63、Gemini-3.8 1.65、Gemini-4 1.66） | OS-Filesystem 上 Qwen3.5-9B 从 Base 1.07 提到 1.54，安全从 0.47 涨到 0.93 |
| **SWE-bench Verified** | Qwen3.8-27B（O: 1.43 vs 1.30）、Gemini-3.8-Flash（1.45 vs 1.41）、Gemini-4-Argon（1.56 vs 1.52）拿第一 | 诚实看短板：Qwen3.5-9B（1.11 vs Meta-Harness 1.14）与 DeepSeek-V4.1-Flash（1.32 vs 1.38）略低，但 Qwen3.5-9B 找到了 5 个非支配前沿点供不同预算选用 |

消融实验（AgentDyn 五模型，Table 5）把两个组件的互补性证得很清楚：
- 去掉帕累托方向引导（w/o Guidance），Gemini-3.8-Flash 的工具调用数暴涨 **34%**（$c_2$ 从 0.32 跌到 0.09）；
- 去掉 NavSkill（w/o Skill），Qwen3.5-9B 的任务效用直接掉 **10 个百分点**（0.89 → 0.79）；
- 两个都去掉，四个模型掉到最低，测试超体积最高暴跌 **90%**。

跨基准迁移（Table 6，Terminal-Bench 2.0 与 SWE-bench 互迁、零额外搜索）：NavRSI 在 **10 组迁移里全部超过目标基准的最佳基础 harness，并在 9 组拿到最高综合分**。DeepSeek-V4.1-Flash 从 Terminal-Bench 迁到 SWE-bench 综合分比 Base 高 42%。唯一没拿第一的是反向迁移，而 Meta-Harness 赢靠的是硬卡工具调用上限，代价是效用几乎腰斩（0.29 对 NavRSI 的 0.59）。把提议模型换成 Gemini-4-Argon 或把目标框架换成 OpenCode 的四组鲁棒性测试里，NavRSI 也全部第一。

## 🔬 最有意思的部分

4.6 节对 AgentDyn + Qwen3.5-9B 的案例拆解非常值得工程团队细读：

1. **安全不一定要靠额外调 LLM 换**：Meta-Harness 早期摸出一个基于 LLM 的注入检测器，安全拉满了，但陷入路径依赖，后面几轮一直在修补这个重方案，最终 token 成本超过 NavRSI 的两倍；而 NavRSI 演化出的确定性过滤器在不增加一次模型调用的前提下，让搜索集全部 600 次 rollout 保持零攻破。
2. **失败经验记下来比盲目重搜值钱**：EvoSafe 里有 4/6 的 LLM 工具门控因为伤及效用被拒，但它没记账，后面继续反复试同类改动；NavSkill 把失败模式写进技能库后直接避开了重复踩坑。
3. **具体根因提示远胜泛泛而谈的约束**：轨迹里发现模型老把「Percentage: 90%」误解成打一折（90% off），在折扣工具触发时加一条定点提示就直接拿下了最后一轮的全部效用增量；给出预期仓库格式让最难题工具调用减半，而写一句泛泛的「避免重复调用工具」反而让调用次数涨了 20%。

## 🤔 我的判断

这是一篇**机制清晰、实验扎实的多目标 harness 优化方法论样本**。它没有把赌注押在更强的提议模型上，而是把「搜索方向」和「修改记忆」拆成帕累托前沿 + 自然语言技能库两个正交部件，并且做了严格的搜索/验证/测试三切分。

**三个亮点：**
1. 把「测整条帕累托前沿的超体积」推到台前，而不是只晒单一综合分，直接对应生产里不同客户/场景对成本和安全的不同预算线。
2. 明确保留 pilot 阶段被拒的失败候选去更新 NavSkill，证明负样本对抑制提议模型重复踩坑有显著价值。
3. 验证了确定性 hook 机制（过滤、过期输出压缩、条件触发提示）在多目标下往往比叠更多 LLM-as-a-guard 更省钱也更稳。

**问题与局限：**
1. 论文的综合排名依赖 L2 范数综合分与固定归一化区间，且部分 SWE-bench 模型（Qwen3.5-9B、DeepSeek-V4.1-Flash）单点综合分略输 Meta-Harness，说明在三目标（无安全项）场景下优势主要体现在前沿覆盖而非绝对单点碾压。
2. 整个搜索依赖强提议模型（Claude Opus 5.5）和离线搜索/验证切分，属于离线批量演化，还没解决线上流式带噪反馈的持续更新问题。
3. Hook 空间只覆盖五类固定切面，不改动底层工作流拓扑或工具定义，遇到需要重构多 agent 协作结构的问题会触顶。

**对工程的直接启发：**
1. 做 harness 自动调优时，不要拿固定加权总分当唯一目标，至少维护一个「效用 / 安全 / token / 工具步数」的帕累托存档，按业务预算选点上线。
2. 把失败的 prompt 或 hook 改动连同「伤了哪个指标」一起沉淀成结构化技能笔记，喂给下一轮改写，比把原始长日志全扔进上下文省 token 且更少原地打转。
3. 防提示注入和降工具调用优先试确定性 hook（正则/结构清洗、过期工具输出折叠、特定工具触发的精准提示），别动不动先挂一层 LLM 审核。
4. 警惕泛化口号式 system prompt（如「少调工具」），它可能适得其反；先从失败轨迹里抓高频具体误解，再写定点条件提示。

一句话：多目标 harness 自进化要跑出能上线的权衡前沿，靠的不是把目标揉成一个总分猛搜，而是让帕累托前沿指明短板、让失败经验教会提议模型别重复踩坑。

---

*觉得有启发的话，欢迎点赞、在看、转发。跟进最新 AI 前沿，关注我*
