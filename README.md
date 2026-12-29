# 考试速通 · Exam Speedrun

[![Agent Skill](https://img.shields.io/badge/Agent_Skill-exam--prep--tutor-2563eb?style=flat-square)](#怎么装)
[![License: MIT](https://img.shields.io/badge/License-MIT-059669?style=flat-square)](./LICENSE)
[![English](https://img.shields.io/badge/Docs-English-7c3aed?style=flat-square)](./README_EN.md)

专门用来应付大学期末、专业课和资格考试的 Agent Skill。

把这门课的大纲、往年真题、平时作业和笔记扔进同一个文件夹，让 Claude Code / Antigravity / Cursor / Codex 先帮你核对考试范围、顺手查一遍作业和教辅答案有没有印错，再写一本零基础能看懂的自学手册。后面看讲义、分批交题、拍照批改、错题重做、刷模拟卷，全都记在同一个 Markdown 文件里，下次打开直接接着学。

[English](./README_EN.md) · [点这里看中文示例手册](./examples/概率统计-示例手册.md) · [Skill 源码](./skills/exam-prep-tutor/SKILL.md)

---

## 长什么样？

先看实际跑出来的效果。遇到几何、公式推导、SQL 流程这种纯文字讲不清的地方，Skill 会直接生成静态 SVG 存在本地 `assets/` 目录里嵌进讲义，离线也能直接看，不会画一堆错位的字符画：

| 数理统计：极大似然估计（内部求导 vs 边界极值） | 数据库：SQL 执行顺序与 `LEFT JOIN` 计数坑 |
| :---: | :---: |
| ![极大似然估计对比](./docs/assets/zh/demo-mle-boundaries.svg) | ![SQL 执行顺序与左连接计数](./docs/assets/zh/demo-sql-pipeline-leftjoin.svg) |

| 大学物理：牛顿环公式推导 | 完整示例手册 |
| :---: | :---: |
| ![牛顿环几何推导](./docs/assets/zh/demo-newton-rings-geometry.svg) | 直接翻一下 [**《概率统计》示例手册**](./examples/概率统计-示例手册.md)：里面有考纲对照表、查出来的作业答案勘误、带图讲义、自测题、错题复测记录和考前 1 页速览。 |

---

## 整体流程

![复习流程](./docs/assets/zh/workflow-loop.svg)

---

## 跟直接拿 AI 聊天复习有啥区别？

直接开个对话框让 AI “帮我划重点、出点题、批改一下”，用个两三天基本都会碰上下面这些毛病：

- **自己瞎猜不考什么**：真题里没见过的知识点，直接告诉你“大概率不考”。这里强制拆成**明确要求 / 明确不考 / 待确认**三类并写明依据，真题没考过只标“样本未见”，除非老师明说不考，否则绝不擅自跳过。
- **作业和教辅印错了也照着讲**：平时作业上的红勾、某宝买的历年解析其实经常有印刷错误和错解。这个 Skill 会把作业和参考答案独立重算一遍，抓出来的错单独列成勘误表。
- **动不动让你“背下来就行”**：空降一堆公式和口诀，换个条件就不会做。这里要求核心公式讲清来龙去脉、能推的用 2–5 步推一遍，还标清楚哪些必须理解、哪些忘了能现推、哪些考场本来就会给常数。
- **批改敷衍，聊长了就忘**：普通聊天批完只给个对错，过两天开新窗口完全忘了你之前错哪。这里所有内容都在同一个 Markdown 文件里，每题固定编号（比如 `C2-Q5`），首答和重做分开记；错题会从错在哪、正解步骤到避坑检查讲透，再换数字出新题让你无提示重做。一章必须**全题批完 + 错题都独立做对 + 正确率 ≥ 80%** 才算通关打 `[x]`。
- **考前乱塞偏题怪题**：全部章节过关后，第一套模拟卷固定按 **80% 跨章打乱的高频常考题 + 20% 你之前错题的换数变式** 来组，先把基本盘稳住；偏难拓展题另放可选卷，同时给你整理一页考前最后十几分钟扫一遍的速览表。

---

## 怎么装

兼容所有支持 `SKILL.md` 的 AI 编程/助手工具（安装完之后 Skill 叫 `exam-prep-tutor`）。

**命令行一键装（推荐）：**

```bash
npx skills add shibozhi4600-cyber/exam-speedrun
```

**或者手动克隆复制：**

```bash
git clone https://github.com/shibozhi4600-cyber/exam-speedrun.git
```

把里面的 `skills/exam-prep-tutor` 整个文件夹复制到你所用工具对应的目录：

| 工具 | 全局路径 | 仅当前项目生效 |
| :--- | :--- | :--- |
| **Claude Code** | `~/.claude/skills/exam-prep-tutor/` | `.claude/skills/exam-prep-tutor/` |
| **Antigravity** | `~/.gemini/config/skills/exam-prep-tutor/` | `.agents/skills/exam-prep-tutor/` |
| **Codex CLI** | `~/.codex/skills/exam-prep-tutor/` | `.codex/skills/exam-prep-tutor/` |
| **Cursor / 其他支持 Agent Skills 的工具** | 复制到对应的全局 skills 目录 | `.agents/skills/exam-prep-tutor/` |

> **小建议**：一门课建一个单独的文件夹，把考试提纲、往年真题 PDF、平时作业照片都放进去，再用工具打开这个文件夹。生成的 `<课程名>考前通关手册.md` 和 `assets/` 配图都会直接存在里面，方便长期维护。

---

## 平时怎么用

不用背特殊口令，跟人说话一样就行（用中文问就自动出中文手册，用英文问就出英文手册）：

- **从零建手册**：`用 exam-prep-tutor 帮我复习这门课。目录里有提纲、近 4 年真题和这学期作业，先理清考试范围、顺便核对作业答案有没有错，再写一本零基础自学手册。`
- **做完几题随时批改（支持拍手写过程）**：`批改一下第 2 章我先做的几题：C2-Q1 选 B，C2-Q2 看照片，C2-Q4 第二步正负号不太确定。`
- **单独核对作业/教辅勘误**：`用 exam-prep-tutor 把这份作业和参考答案重新算一遍，有印错或写错的记进手册，顺便把作业里考到但提纲没写的证明补进去。`
- **隔天接着学**：`继续学我的《概率论》考前通关手册。`
- **考前出模拟卷和速览表**：`手册里的章节都通关了，给我出一套模拟卷，再整理一页考前速览。`

---

## 目录结构

为了避免每次只批改几道题也把写教材的一大堆规则全塞进上下文里烧 Token，主文件只保留总流程和考纲核对规则，各阶段的细则拆在 `references/` 下按需读取：

```text
skills/exam-prep-tutor/
├── SKILL.md                           # 总流程、共用约束与考纲核对（约 8.6 KB）
└── references/
    ├── authoring-and-audit.md         # 写讲义与自测题的标准 + 交付前自查清单
    ├── grading-and-mastery.md         # 分批批改、错题详讲、换数复测与过关标准
    ├── review-and-mocks.md            # 间隔抽查、模拟卷组卷顺序与考前 1 页速览
    ├── handbook-template.zh.md        # 中文手册模板
    └── handbook-template.md           # 英文 / 通用手册模板
```

---

## 提前说清楚几个限制

- **比较吃上下文和 Token**：它是按“完整啃下一门课”来设计的，不适合只想 30 秒随便看个重点的场景；尽量用推理强、上下文长、能直接改本地文件的模型。
- **拍照批改和画图看模型水平**：手写字很潦草、或者几何图特别复杂时，准不准完全取决于你背后接的模型本身。
- **不给真题不会替你瞎押题**：如果文件夹里只有课堂笔记、没有考纲和真题，它只会按笔记排一个学习顺序，考试相关项全部标成待确认。
- **看手册推荐用 VS Code、Obsidian 或 Typora**：里面用到了 LaTeX 公式、Mermaid 路线图和本地 SVG 配图，用纯记事本看会比较痛苦。

---

## 写在最后

里面的每条规矩都不是凭空想出来的，而是在备考大学物理、数理统计、数据库、离散数学和 CCF-CSP 这 5 门课的时候，被 AI 坑一次就补一条慢慢攒出来的（改动记录见 [CHANGELOG.md](./CHANGELOG.md)）。

项目采用 [MIT License](./LICENSE)，欢迎自取、魔改或提 Issue。
