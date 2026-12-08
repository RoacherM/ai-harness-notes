---
month: 202612
week: 2
date: 2026-12-08
type: 动态解读
slug: InteroperableContext
---

# 四家签字要让 skills 和知识库跨 agent 带走，对话历史、记忆和个性化却写明可以留在平台里

你有没有过这种体验：在一个 agent 里攒了一套 skills、一份项目指令、一堆整理过的资料，想换到另一个 agent 试试，结果发现要重新交代一遍。更麻烦的是那些没写下来的东西：它跟你聊了几个月，记住了你的偏好和习惯，这些根本没有导出按钮。**问题是：agent 越来越懂你，这份「懂」到底归谁，能不能跟着你走。**

12 月 7 日（美东周一），Nvidia、微软、OpenAI、Notion 在新网站 [interoperable-context.org](https://interoperable-context.org/letter) 发了一封公开信，标题 **Interoperable Context**，同时宣布成立同名 working group。看完我的感受是：这封信本身没有任何技术内容，它是一份意向声明，真正值得读的是它划的那条线。线的一边是 skills、插件、指令、知识库和文档，四家承诺让它们可携带；线的另一边是对话历史、记忆、个性化和平台内部状态，原文说用户和平台「可能合理地期望」这些留在单个 agent 或平台内部。最让人换工具困难的那部分，恰好在线的另一边。

## 核心摘要

公开信把 agent 的「context」定义为让智能变得有用的东西：习惯和偏好、信任的信息源、工作方式、一封好邮件长什么样。它给出三个「可互操作的 context」例子：多个 agent 共用的知识库；从单一来源复用、任何 agent 都能用的插件、skills 和指令；一个 agent 生成、另一个 agent 能接着用的文档和产物。承诺只有两句：**已有标准就采用并扩展；没有标准就一起制定。** 它点名四个已有标准作为地基：MCP、AGENTS.md、Agent Skills、Agent Plugins，并说这些「只是开始」。信里没有新规范、没有时间表、没有治理机构，加入 working group 的方式是发邮件到 join@interoperable-context.org。多家媒体（The Daily Context、i10X）都把它定性为意向声明而非技术标准。名单上没有 Anthropic 和 Google，而四个被点名的标准里，MCP 和 Agent Skills 都出自 Anthropic。

## 信息卡

- **名称**：Interoperable Context（公开信 + 同名 working group）
- **发起方**：Nvidia、Microsoft、OpenAI、Notion
- **发布时间**：2026-12-07，网站标注 Last updated December 7, 2026
- **原文**：[interoperable-context.org/letter](https://interoperable-context.org/letter)
- **X 入口**：[Ivan Zhao 宣布帖](https://x.com/ivanhzhao/status/2129992661776175355)；[Rohan Paul 转述帖](https://x.com/rohanpaul_ai/status/2130051156709900305)
- **性质**：意向声明，无规范、无时间表、无治理机构

---

## 🎯 为什么这件事值得写

Notion 创始人 Ivan Zhao 在 X 上的说法是：「Customers' context belongs to customers, and it should work across every model and every agent.」据 Bloomberg 报道，他告诉记者 Notion 的 agent 上个月开始生成比人类用户更多的数据，也说这个 group 关心的是「what the agent reads and writes, specifically things like skills, memories, the plugins」。The Next Web 注意到这里有落差：口头上点了 memories，公开信却把 memories 和 personalization 列进了可以留在平台内的那一类。

微软 Charles Lamanna 在 X 上的说法是客户应该拥有并掌控驱动 agent 的数据。所以从口号看，这是一场关于「context 归用户」的表态；从文本看，它只承诺了其中一部分 context。

## 🏗️ 事实卡：四项标准各管哪一段

| 标准 | 承载什么 | 来源 | 现在谁管 |
| --- | --- | --- | --- |
| MCP | agent 连工具和数据 | Anthropic | Linux Foundation 旗下 Agentic AI Foundation（AAIF），2025 年 12 月起 |
| AGENTS.md | 给 coding agent 的项目指令文件 | OpenAI | AAIF，2025 年 12 月起 |
| Agent Skills | 一个带 SKILL.md 的文件夹，装指令、脚本和参考资料 | Anthropic | AAIF，2026 年 10 月 22 日捐入 |
| Agent Plugins 1.0.0 | 打包 skills 和 MCP server 的插件格式，根目录 plugin.json，skills 在 skills/，MCP 配置在 mcp.json | Vercel 发起提案 | 技术指导委员会成员来自 Amazon、Cursor、Microsoft、OpenAI、Vercel |

AAIF 由 Anthropic、Block 和 OpenAI 共同发起。也就是说，公开信点名的地基里，MCP、AGENTS.md、Agent Skills 已经有一个中立的基金会在管，而这四家另起了一个 working group，名单里没有 Anthropic。The Register 的标题直接调侃这是「为了解决 agent 标准太多的问题，又成立了一个标准团体」。

## 🧪 承诺范围：什么能带走

公开信的三组例子，加上它点名的标准，可以对出一张表：

| context 类型 | 公开信怎么说 | 今天有没有现成格式 |
| --- | --- | --- |
| 插件、skills、指令 | 从单一来源复用，任何 agent 都能用 | 有：Agent Skills、Agent Plugins、AGENTS.md |
| 多 agent 共用的知识库 | 列为可互操作的例子 | 没点名格式 |
| agent 生成、另一个 agent 用的文档和产物 | 列为可互操作的例子 | 没点名格式 |

它给的三个落地场景是：企业换新 agent 不用重建指令、skills、文档和产物；工程团队换新的 coding agent，新 agent 已经知道怎么处理这个代码库；营销或客服团队用同一个知识库、同一套 skills 跑多个 agent。

## 🔬 缺口：记忆不在承诺里

原文这一句是关键：

> Not all data needs to be interoperable: users and platforms may reasonably expect conversation histories, memories, personalization, and other internal states to be kept private within an agent or host platform, and providers may need to protect proprietary model and system information.

注意措辞是「may reasonably expect」，不是「must」。它没有禁止记忆可携带，只是把记忆、对话历史、个性化、内部状态，以及厂商的专有模型和系统信息，划出了这封信的承诺范围。Bloomberg 经 Reuters 转述的一点是，不加入这个 group 的软件公司仍然可以通过 API 做兼容。

所以对用户来说，自己写下的指令和 skills 有机会跟着走；agent 在长期使用中学到的关于你的东西，公开信没有给任何承诺。

## 🧭 对 Byron 的含义：skills 跨 harness 分发

你一直在关心 skills 跨 harness 分发，这封信对这件事的直接影响很小，但方向是对的：

1. **skills 是公开信里最有现成格式的一类。** Agent Skills 已捐给 AAIF，Anthropic 的公告说已有 70 多个 agent 平台接入，skills.sh 上发布超过 100 万个 skill。写在 SKILL.md 文件夹里的东西，本来就不绑某一家。
2. **打包层也有了。** Agent Plugins 1.0.0 把 skills 和 MCP server 放进一个插件包，委员会里有 Microsoft 和 OpenAI。如果你要把一组 skills 加它依赖的 MCP 一起发给 Pi、Codex、Claude Code 等不同 harness，这一层比单独拷 skill 文件夹更完整。
3. **记忆和会话交接仍要自己做。** 你之前关注的记忆来源追踪、跨 agent 交接，这封信不覆盖。公开信没有给出记忆导出格式，短期也看不到。
4. **要盯的是知识库和产物这两格。** 公开信把它们列为例子，却没有点名格式。如果 working group 之后真的出规范，那才是新增量；在那之前，它只是表态。

## 🤔 我的判断

**定位：** 这是一次行业表态，不是技术发布。它把「context 可携带」变成了四家公司的公开承诺，但承诺的边界比口号窄。

**亮点：**

- 不另起炉灶，明确说已有标准就采用并扩展。这比再造一个通用格式务实。
- 范围写得具体：三类例子清楚，排除项也写出来了，读者能直接看出哪些东西不在里面。
- 由 Notion 牵头，把知识库这类非代码 context 摆上了台面。MCP 和 Agent Skills 解决的是工具连接和指令复用，知识库和 agent 产物还没有共享格式。

**问题与局限：**

- 没有规范、没有时间表、没有治理机构，也没说和 AAIF 是什么关系。
- 记忆、对话历史、个性化被划出范围，而这恰恰是用户换工具时最难带走的部分。
- Anthropic 和 Google 不在名单上，而 MCP 和 Agent Skills 都出自 Anthropic。媒体报道里也没有两家的公开立场。

**对工程的直接启发：**

1. 可复用的工作流程继续写成 Agent Skills，仓库规则继续写 AGENTS.md，这两样今天就能跨 harness 用。
2. 需要一起分发 skills 和 MCP 依赖时，看 Agent Plugins 的打包格式。
3. 记忆不要指望平台间互通，重要的记忆自己存一份可控的副本。
4. 关注 working group 是否给知识库和 agent 产物出格式，那是判断这封信有没有落地的信号。

一句话：四家承诺让你带走自己写下的 skills 和资料，但 agent 学会的关于你的东西，这封信没说能带走。

---

*觉得有启发的话，欢迎点赞、在看、转发。跟进最新 AI 前沿，关注我*
