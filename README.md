# 考试速通 · Exam Speedrun

[![Agent Skill](https://img.shields.io/badge/Agent_Skill-exam--prep--tutor-2563eb?style=flat-square)](#安装方法)
[![License: MIT](https://img.shields.io/badge/License-MIT-059669?style=flat-square)](./LICENSE)
[![Language](https://img.shields.io/badge/输出语言-跟随你的提问语言-7c3aed?style=flat-square)](#语言说明)

一个帮你速通期末、专业课和资格考试的 Agent Skill。把往年真题、考试大纲、平时作业和课堂笔记丢给它，它会先核对考试范围、查一遍作业和参考答案有没有错，再生成一本零基础能看懂的自学手册；后面你可以在同一个文件里持续做题、批改、复测错题和刷模拟卷。

[English README](./README_EN.md) · [示例手册](./examples/Probability-Mini-Handbook-Demo.md) · [Skill 源码](./skills/exam-prep-tutor/SKILL.md)

---

## 为什么不用普通聊天直接让 AI 帮我复习？

平时直接问 AI“帮我整理重点、出几道题、批改一下”，复习几轮之后经常会遇到几个问题：

| 常见痛点 | 普通对话 | 使用本 Skill（`exam-prep-tutor`） |
| :--- | :--- | :--- |
| **划范围靠猜** | 真题里没出现过的知识点，随口说一句“大概率不考” | 严格分成**明确要求、明确不考、待确认**三类并标明出处；真题没出现只记作“样本未见”，不会擅自跳过 |
| **盲信参考答案** | 作业和教辅答案照单全收，答案印错了也照着讲 | 独立重新算一遍，发现作业答案或教辅解析里的印刷、逻辑错误会单独列出来提醒你 |
| **跳过原理直接让背** | 扔出一个公式或口诀让你“背下来就行” | 讲清楚为什么成立，能简推的用 2–5 步推一遍；顺手标注哪些要理解、哪些能现推、哪些考场会给常数不用背 |
| **画图乱七八糟** | 喜欢用字符画（ASCII）画几何图或流程图，经常错位 | 禁止用字符画；需要配图时自动生成清晰的静态 SVG 存在本地 `assets/` 目录并嵌入讲义 |
| **批改敷衍、聊长就忘** | 只给对错和一句话提示，开新对话就忘了之前哪题错 | 所有内容存在同一个 Markdown 手册里，每题有固定编号（如 `C2-Q5`）；首答和重做分开记，错题会逐步讲透，再换数字出新题让你独立重做；全题批完、错题过关且正确率 ≥ 80% 才算通过本章 |
| **考前乱出题** | 照抄做过的原题，或者一上来就给一堆偏题难题 | 过完手册后，先出一套贴合考试的综合卷（约 80% 跨章打乱的高频常考题 + 20% 你之前错题的换数变式），偏难拓展题放到后面的可选卷；另外整理一页考前速览方便最后十几分钟看 |

---

## 它是怎么工作的

![Exam Prep Tutor 工作流程](./docs/assets/workflow-loop.svg)

为了省 Token，这个 Skill 把规则按阶段拆成了几个文件。主文件 `SKILL.md`（约 8.6 KB）只保留总流程和考纲整理规则；写讲义、批改复测、出模拟卷的详细规则放在 `references/` 里，用到哪个阶段再读哪个文件：

```text
skills/exam-prep-tutor/
├── SKILL.md                           # 总流程、共用规则与考纲核对
└── references/
    ├── authoring-and-audit.md         # 讲义编写要求 + 交付前检查清单
    ├── grading-and-mastery.md         # 批改、错题讲解、变式复测与章节过关标准
    ├── review-and-mocks.md            # 间隔复习、模拟卷组卷顺序与考前 1 页纸速览
    ├── handbook-template.md           # 英文 / 通用手册模板
    └── handbook-template.zh.md        # 中文手册模板
```

---

## 实际生成效果示例

下面的配图都是自动生成的静态 SVG，直接跟着 Markdown 文件存在本地，断网也能正常看：

| 数理统计：极大似然估计的内部极值与边界极值 | 数据库：SQL 实际执行顺序与 `LEFT JOIN` 计数陷阱 |
| :---: | :---: |
| ![MLE 边界极值对比](./docs/assets/demo-mle-boundaries.svg) | ![SQL 执行顺序与左连接陷阱](./docs/assets/demo-sql-pipeline-leftjoin.svg) |

| 大学物理：牛顿环公式的几何推导 | 完整示例手册 |
| :---: | :---: |
| ![牛顿环几何推导](./docs/assets/demo-newton-rings-geometry.svg) | 点开看 [**示例手册（概率统计节选）**](./examples/Probability-Mini-Handbook-Demo.md)，里面有完整的考纲表、答案勘误、讲义正文、自测题、批改记录和考前速览。 |

---

## 安装方法

目录结构遵循通用的 Agent Skills（`SKILL.md`）规范，没有绑定特定软件，主流 AI 编程/助手工具都能直接用（安装后的 Skill 名为 `exam-prep-tutor`）。

### 方式一：命令行一键安装（推荐）

```bash
npx skills add shibozhi4600-cyber/exam-speedrun
```

### 方式二：手动复制

先拉取仓库，再把 `skills/exam-prep-tutor` 复制到你所用工具的 skills 目录里：

```bash
git clone https://github.com/shibozhi4600-cyber/exam-speedrun.git
```

| 工具 | 全局目录 | 当前项目目录 |
| :--- | :--- | :--- |
| **Claude Code** | `~/.claude/skills/exam-prep-tutor/` | `.claude/skills/exam-prep-tutor/` |
| **Antigravity** | `~/.gemini/config/skills/exam-prep-tutor/` | `.agents/skills/exam-prep-tutor/` |
| **Codex CLI** | `~/.codex/skills/exam-prep-tutor/` | `.codex/skills/exam-prep-tutor/` |
| **Cursor / 其他支持 Agent Skills 的工具** | 复制到对应的全局 skills 目录 | `.agents/skills/exam-prep-tutor/` |

> **建议用法**：把这门课的资料（考试提纲、往年真题 PDF、作业照片）放到一个文件夹里，用你的 AI 工具打开这个文件夹，这样它就可以直接读写同一个 `<课程名>考前通关手册.md` 和同级的 `assets/` 图片目录。

---

## 语言说明

Skill 的规则文件用英文编写，但**输出内容完全跟着你的提问语言走**：
- 用中文提问：自动使用 [`handbook-template.zh.md`](./skills/exam-prep-tutor/references/handbook-template.zh.md)，生成 `<课程名>考前通关手册.md`。
- 用英文或其他语言提问：自动使用英文或对应语言输出。
- 续学已有手册时，会直接沿用原来的文件名、题号和历史记录。

---

## 平时怎么跟它说话（常用示例）

不需要背任何特殊指令，正常说话就行：

**1. 刚拿到资料，从零建复习手册**
```text
用 exam-prep-tutor 帮我准备这门课。文件夹里有考试提纲、近 4 年真题和这学期的平时作业。
先帮我理清楚考试范围，顺便检查一下作业答案有没有错，然后写一本零基础能看懂的自学手册。
```

**2. 做完几题发给它批改（支持拍照）**
```text
批改一下第 2 章我先做的这几题：
C2-Q1：选 B
C2-Q2：[附手写过程照片]
C2-Q4：第二步正负号不太确定
```

**3. 专门核对一份作业或教辅答案**
```text
帮我用 exam-prep-tutor 重新算一遍这份作业和参考答案，看看里面有没有印错或写错的地方，记进手册；作业里考到但提纲没写的证明题也帮我补进去。
```

**4. 下次打开接着学**
```text
继续学我的《概率论》复习手册。
```

**5. 全部学完后刷模拟卷、整理考前速览**
```text
手册里的章节我都过关了，帮我出一套模拟卷，顺便整理一页考前速览。
```

---

## 使用前需要了解的几点

- **比较费 Token**：它更适合用来系统复习一整门课，不适合只想花半分钟随便问个重点的场景；建议搭配上下文窗口大、推理能力强、支持读写文件的模型使用。
- **看图批改和画图效果取决于模型本身**：手写字太潦草或几何图特别复杂时，识别和绘图准确度受限于你当前使用的模型。
- **需要提供真实资料**：如果没有大纲、真题或作业，它只会按笔记排一个临时学习顺序，不会替你瞎猜必考题。
- **阅读方式**：手册里包含公式（LaTeX）、流程图（Mermaid）和本地 SVG 图片，推荐用 VS Code、Obsidian 或 Typora 打开阅读。

---

## 来源与协议

里面的规则都是在复习大学物理、数理统计、数据库、离散数学和算法竞赛这 5 门课的过程中，边用边改攒下来的（详见 [CHANGELOG.md](./CHANGELOG.md)）。

基于 [MIT License](./LICENSE) 开源。
