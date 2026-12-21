---
month: 202612
week: 3
date: 2026-12-21
type: 论文解读
slug: EvoGraph
---

# 自进化 Coding Agent 越学越菜？16 组评测里经典基线 11 组反不如不学，演化历史图把跨库污染压掉 95.4%

你有没有过这种体验：满心欢喜给 coding agent 接了一套「自动沉淀经验 / 技能自进化」机制，指望它修完十个 issue 以后越来越顺手，结果跑着跑着发现知识库膨胀到两千多条，agent 每次干活前先翻出一堆早就过时的补丁细节，甚至把 Django 仓库的修法生搬硬套到另一个毫不相干的仓库里，最后解题率不升反降，还不如干干净净的裸 agent？

行业里把这类做法统称为 **knowledge self-evolution（知识自进化）** 或 **skill evolution（技能演化）**。大家默认「多攒经验总是好的」，却很少追问一个致命问题：**当代码仓库在持续演化、任务横跨多个仓库时，直接原地覆盖（in-place overwrite）或无脑追加的扁平知识库，是不是正在把经验越改越歪？**

这篇 **History-Aware and Scope-Constrained Skill Evolution for Coding Agents** 来自浙江大学（Xuyang Zheng、Zhonghao Jiang、Zhongxin Liu、Shuiguang Deng）与蚂蚁集团（Tao Jiang、Jianfeng Chen）。作者提出 **EvoGraph**，用一张「演化历史图（Evolution History Graph, EHG）」同时锁住技能的**演化脉络**和**仓库作用域**，在 SWE-bench Verified 与 SWE-bench Pro、四款大模型（Qwen3.6-27B、GPT-5 mini、DeepSeek-V4-Flash、GPT-6-Luna）上跑了完整对照。看完我的感受是：**这篇最值钱的不是又发明了一个记忆模块，而是用极硬的数据戳破了「扁平知识库自进化」的幻觉——把版本历史和仓库边界做成图结构约束，才能让技能库既不臃肿也不串味。**

## 核心摘要

针对 coding agent 在持续演化的多仓库软件工程任务中，现有知识自进化方法因「盲目原地更新（history-blind）」导致知识退化（冗余堆积、过度贴合单个任务）以及因「缺乏作用域约束（scope-unaware）」导致跨仓库污染的问题，论文提出基于演化历史图（EHG）的技能自进化框架 **EvoGraph**。EHG 将每个技能版本存为带内容、路由描述、仓库作用域（`general` 或特定仓库）与激活状态的节点，并用 `revision`（修订）、`derivation`（派生）与 `consolidation`（合并）三类有向边保留完整演化谱系；在技能复用阶段通过仓库作用域语义锚定与演化图扩展仅向 agent 暴露当前仓库合法的活跃技能，在技能维护阶段通过回溯历史前驱版本对比来决定跳过、更新或新建，并严格隔离跨库修改。在按提交时间严格排序防泄漏的 SWE-bench Verified 与 SWE-bench Pro 评测中，EvoGraph 在 Qwen3.6-27B、GPT-5 mini、DeepSeek-V4-Flash、GPT-6-Luna 全部 8 组设置中均拿下最高解题率，相对全部基线平均提升 6.90%–14.04%（最高相对提升 31.21%）；在 SWE-bench Pro 上维持的活跃知识条目比原基线少 9.10–11.86 倍，演化历史将过度特化的更新动作从 19/28 压到 3/35，作用域约束则将跨仓库污染技能调用直接砍掉 95.4%。

## 论文信息

- **标题**：History-Aware and Scope-Constrained Skill Evolution for Coding Agents
- **作者**：Xuyang Zheng, Zhonghao Jiang, Zhongxin Liu, Tao Jiang, Jianfeng Chen, Shuiguang Deng
- **机构**：浙江大学、蚂蚁集团
- **链接**：[arXiv:2612.28888](https://arxiv.org/abs/2612.28888)（2026-12-18） · [GitHub: xuanZH424/EvoGraph](https://github.com/xuanZH424/EvoGraph)

---

## 🎯 为什么这件事值得写

把 coding agent 的轨迹提炼成可复用 memory 或 skill，已经是过去一年最火的方向之一（如 ReasoningBank、MemGovern、Live-SWE-agent）。但真实软件工程有两个绕不开的现实：**代码库在不断变更**，以及**技能库往往服务于多个仓库**。

论文在实验里先给扁平自进化泼了一盆冷水：在 4 个模型 × 2 个基准 × 2 条经典知识累积基线（ReasoningBank、MemGovern）共 **16 组对照里，这两条基线竟然有 11 组反而不如不带自进化的通用 coding agent（mini-SWE-agent / Claude Code）**！

作者把这种「越学越菜」归结为两种结构性病灶：
1. **知识退化（Knowledge Degeneration）**：现有方法只在扁平列表里原地覆盖或每次任务固定追加，既不记得上一版改了什么，也不知道某条规则是不是之前早就试过又删掉的。久而久之，技能库要么无限复制相似条目，要么不断把某一次 bug 的特例条件塞进通用技能里，把原本好用的技能改废。
2. **跨仓库污染（Cross-Repository Contamination）**：没有作用域边界，检索时会把 A 仓库的专属 API 约定拉进 B 仓库任务，更新时又会把 B 仓库的局部修复经验反写进通用技能，污染后续所有仓库。

## 🏗️ 机制 / 任务定义

EvoGraph 构建在 Claude Code 之上，核心数据结构是 **演化历史图（Evolution History Graph, EHG）**。第 $t$ 轮维护后，图记为 $\mathcal{G}_t = (V_t, E_t)$：

- 每个节点 $v \in V_t$ 是一个技能版本四元组：
  $$v = \big\langle c(v),\, d(v),\, \sigma(v),\, a(v) \big\rangle$$
  其中 $c(v)$ 是技能本体（`SKILL.md` 指令及配套脚本资源），$d(v)$ 是路由描述（名称、简介、何时触发），$\sigma(v) \in \{\textsc{general}, r\}$ 是仓库作用域（通用或特定仓库 $r$），$a(v) \in \{\textsc{active}, \textsc{inactive}\}$ 是激活状态。**历史版本不会删除，而是置为 `inactive` 留作比对依据。**
- 每条有向边 $\langle u, \ell, v \rangle \in E_t$ 标注三种演化关系：`revision`（单技能修订迭代）、`consolidation`（多技能合并）、`derivation`（记录某次 rollout 调用了哪些技能并催生了哪些新版本）。

围绕 EHG，EvoGraph 跑两条闭环流水线：

**1. 作用域受限的技能复用（Scope-Constrained Skill Retrieval）**
给定任务描述 $q$ 与当前仓库 $r$，先切出受限子图 $\mathcal{G}_t(r)$，只保留 $\sigma(v) = \textsc{general}$ 或 $\sigma(v) = r$ 的节点及其内部边：

$$V_t(r) = \{v \in V_t \mid \sigma(v) = \textsc{general} \lor \sigma(v) = r\}$$

先按 $q$ 与 $d(v)$ 的嵌入相似度选出 Top-$N$ 语义锚点（注意：即使命中的是旧的 `inactive` 版本也能锚定），再沿演化边顺藤摸瓜扩展到当前 `active` 候选版本，最后由路由器挑出最终暴露给 coding agent 的技能集 $S_t$。

**2. 历史感知的技能维护（History-Aware Skill Maintenance）**
任务结束后，经验抽取器把轨迹 $\tau_t$ 和测试反馈 $f_t$ 提炼成带代码/轨迹引用的原子经验；随后从 $S_t$ 出发在 $\mathcal{G}_t(r)$ 里做扩展，并沿 `revision` 与 `consolidation` 边**逆向回溯全部历史前驱版本**，构成维护子图。技能编辑器对照活跃版本及其历史前驱，做三选一：
- **skip**：经验已被覆盖，跳过不添乱；
- **update**：在副本上修订（原版本标为 `inactive` 并连 `revision` 边）；编辑器专门对照前驱版本检查是否塞入了过度贴合单任务的窄条件，或重复添加早被删掉的旧规则；
- **create**：仅对独立可复用能力新建技能。

同时强制作用域检查：依赖特定仓库 API/路径/约定的改动，只能落在 $r$-scoped 技能里，绝不许写进 `general` 技能，更不可能触碰其他仓库的节点。

## 🧪 关键证据或主结果

为了杜绝时间穿越泄漏，作者将 SWE-bench Verified 与 SWE-bench Pro 的所有样本严格按 base commit 时间戳排序，初始化 EHG 只用来自非基准仓库的 1,000 条 SWE-smith 样本且只留 `general` 技能，评测中在线演化且各组隔离。主表（表 1）结果如下：

| 模型 | 方法 | SWE-bench Verified (%) | SWE-bench Pro (%) | Pro 相对提升 (EvoGraph vs 基线) |
| --- | --- | ---: | ---: | ---: |
| Qwen3.6-27B | mini-SWE-agent | 65.60 | 45.69 | ↑14.38% |
| Qwen3.6-27B | Claude Code | 66.00 | 46.65 | ↑12.03% |
| Qwen3.6-27B | Live-SWE-agent | 62.60 | 43.77 | ↑19.40% |
| Qwen3.6-27B | MemGovern | 63.60 | 47.19 | ↑10.74% |
| Qwen3.6-27B | ReasoningBank | 64.40 | 39.83 | ↑31.21% |
| **Qwen3.6-27B** | **EvoGraph** | **71.20** | **52.26** | – |
| GPT-5 mini | 最强基线 (Live/CC) | 54.80 | 35.02 | ↑12.11% (vs CC) |
| **GPT-5 mini** | **EvoGraph** | **59.20** | **39.26** | – |
| DeepSeek-V4-Flash | 最强基线 (RB/Live) | 73.80 | 48.70 | ↑8.42% (vs Live) |
| **DeepSeek-V4-Flash** | **EvoGraph** | **75.80** | **52.80** | – |
| GPT-6-Luna | 最强基线 (CC/Mem) | 75.80 | 48.42 | ↑9.62% (vs CC) |
| **GPT-6-Luna** | **EvoGraph** | **78.40** | **53.08** | – |

在 Qwen3.6-27B 上的消融实验（表 2）清晰拆开了每个模块的净贡献：

| 变体 | SWE-bench Verified (%) | 相对变化 | SWE-bench Pro (%) | 相对变化 |
| --- | ---: | ---: | ---: | ---: |
| **EvoGraph (完整版)** | **71.20** | – | **52.26** | – |
| w/o EHG Initialization | 69.60 | ↓2.25% | 51.71 | ↓1.05% |
| w/o Scope-Constrain | 70.00 | ↓1.69% | 49.66 | ↓4.98% |
| w/o Evolution History | 67.60 | ↓5.06% | 48.70 | ↓6.81% |
| w/o History-Aware Maintenance | 66.80 | ↓6.18% | 47.74 | ↓8.65% |
| w/o EHG (退化为 Claude Code) | 66.00 | ↓7.30% | 46.65 | ↓10.73% |

几个值得冷静看的数字：
- **Token 成本确实涨了**：相比裸 Claude Code，EvoGraph 的单题平均 token 消耗略高（例如 Qwen3.6-27B 在 Pro 上从 2.937M 增至 3.457M），但墙钟时间在 8 组设置中有 6 组反而比 Claude Code 更短（例如 GPT-5 mini 在 Pro 上 20.32 min vs 21.43 min），且附录报告在等 token 预算下仍稳定高于 Claude Code 和 ReasoningBank。
- **单看 Verified 的边际增益在变小**：DeepSeek-V4-Flash 在 Verified 上相对最强基线只涨了 2.71%，但在更难、仓库更复杂的 SWE-bench Pro 上仍拿到 8.42%–11.89% 的显著相对提升——说明**越是长周期、多仓库的硬任务，历史与作用域约束越值钱**。

## 🔬 最有意思的部分

Section 5 的知识库演进分析，藏着三个非常反直觉的实证发现：

1. **知识库小了十倍，不是学得少，而是「改旧不乱建」**：在 SWE-bench Pro 上，ReasoningBank 机械地每题塞 3 条经验，线性膨胀到 **2,193 条**；Live-SWE-agent 在 DeepSeek-V4-Flash 和 Qwen3.6-27B 上分别堆出 **2,858 条** 和 **2,238 条**。而 EvoGraph 最终活跃技能只有 **207–241 条**（比原基线少 9.10–11.86 倍）。它并不是躺平不学：三款模型上它修订已有技能 **433–489 次**（约为活跃技能数的两倍），并主动跳过已覆盖经验 **134–174 次**。
2. **用「保存脚本」当技能载体其实很不靠谱**：作者抽检了 Live-SWE-agent 写下的 50 条工具脚本，发现 **77.33%** 只是特定编辑/搜索操作，**95.33%** 直接硬编码了当前任务的专属信息；更离谱的是在 GPT-5 mini 上 Live-SWE-agent 只存下 56 条脚本，人工一查发现模型把 **94.00%** 的脚本都当一次性 inline Python 跑完就扔了，根本没觉得值得复用。
3. **演化历史真的拦住了「越改越窄」**：对比完整版与 `w/o Evolution History`（同样有维护与合并，只是不给看历史版本），人工抽检 50 个样本发现：**冗余新建从 2/16 降到 0/11，过度特化更新从 19/28 暴降到 3/35**；而加上 `Scope-Constrain` 后，跨仓库污染技能调用直接减少 **95.4%**。

## 🤔 我的判断

- **定位**：一篇切中 coding-agent 持续学习核心痛点的 **工程方法与系统设计论文**，把软件工程里的版本控制（git history）和作用域隔离（repo scoping）思想，干净地搬进了 agent 技能库。
- **三个亮点**：
  1. **评测设计极讲武德**：按 commit 时间戳严格排序、离线初始化绝不碰基准仓库，避免了自进化论文最常见的「未来代码泄漏」水分；
  2. **消融和人工抽检互证**：不仅给总分，还把冗余 create（0/11）、过度特化 update（3/35）和跨库污染（↓95.4%）一条条算清；
  3. **代码与数据已开源**（`xuanZH424/EvoGraph`），且直接长在 Claude Code + Harbor 生态上，迁移到真实研发工作流门槛很低。
- **问题与局限**：演化维护环节本身需要额外调用经验抽取器和技能编辑器，带来了 token 开销增长；目前作用域只分了两层（`general` 和单仓库 `r`），对于大型 monorepo 里的跨模块共享技能，或者同一技术栈下多仓库共用的框架级技能，二元划分略显粗糙；此外，测试反馈 $f_t$ 在真实生产环境里未必每次都像 SWE-bench 那样干净确定。
- **对工程的直接启发**：如果你在维护团队或个人的 `SKILL.md` 技能库，立刻立两条硬规矩——第一，**永远别原地覆盖技能而不给编辑器看历史 diff**，让维护器看到「上一版为什么这么写、删过什么」，能极大压制技能越改越像特例补丁的退化；第二，**显式给技能打上 `scope: global | repo:<name>` 标签并在路由前先硬过滤**，比指望 embedding 相似度自己分辨「这条经验属不属于当前仓库」靠谱得多。

自进化 agent 真正的瓶颈从来不是「怎么从轨迹里多抽几条经验」，而是「怎么在几百次迭代之后，别让新经验把旧智慧一点点污染烂」。

---

*觉得有启发的话，欢迎点赞、在看、转发。跟进最新 AI 前沿，关注我*
