# Exam Prep Tutor（真题定界 · 零基础系统自学 Agent Skill）

[![Agent Skill](https://img.shields.io/badge/Agent_Skill-SKILL.md-2563eb?style=flat-square)](#安装方法)
[![License: MIT](https://img.shields.io/badge/License-MIT-059669?style=flat-square)](./LICENSE)
[![Language: Adaptive](https://img.shields.io/badge/输出语言-自动适配_(中%2F英%2F多语言)-7c3aed?style=flat-square)](#多语言与中文支持)

**把往年真题、考试大纲、平时作业和课堂笔记，转化为「证据定界 + 零基础自洽教材 + 有状态错题复测闭环 + 仿真模拟考」的开源 Agent Skill。**

[English README](./README.md) · [脱敏完整示例手册](./examples/Probability-Mini-Handbook-Demo.md) · [核心规则 SKILL.md](./skills/exam-prep-tutor/SKILL.md)

---

## 为什么不用普通 Prompt 直接让 AI “帮我复习”？

直接让大模型“帮我划重点、出题、批改”，在真实备考场景下几乎一定会踩 6 个坑：**胡乱脑补不考范围、盲信教辅错答案、空降公式让你硬背、批改只给对错不讲错因、换个对话就忘进度、考前给你塞一堆偏难怪题打崩心态。**

`exam-prep-tutor` 把考前复习改造成了一套**单文件有状态的学习引擎**：

| 维度 | 普通“帮我复习”对话 | 使用 `exam-prep-tutor` |
| :--- | :--- | :--- |
| **考纲定界** | 靠猜划重点；真题没见过就瞎说“大概率不考” | 严格区分 **明确要求 / 明确不考 / 本次范围待确认** 并逐条附出处；「样本未见」绝不推断为不考 |
| **作业与教辅** | 盲信红勾与印刷答案，把错解教给你 | **严禁盲信参考答案**；独立验算平时作业与教辅，将查出的印刷/逻辑硬伤集中记录勘误 |
| **讲义深度** | 一句话口诀糊弄、“背下来就行”，增补考点草草带过 | 底层机制 + 2–5 步推导 + 三层公式分级 + 同词异义并排消歧 + 算子链先拆数据流再简写 + 2 秒常识自检 |
| **直观配图** | 经常吐出歪七扭八的 ASCII 字符画，越看越晕 | **零 ASCII 绘图**；在同级 `assets/` 自动生成清晰静态 SVG 矢量图并嵌入讲义（支持交互组件的环境亦可实时渲染） |
| **批改与通关** | 只报对错或一句提示；新开会话忘记上次错在哪 | 按稳定题号（如 `C2-Q5`）持久建档，首答与复测分列，对每个错题做**三段式详讲**，出**防意外掩盖变式题**，满足 **全题已批 + 薄弱点无提示独立通过 + 正确率 ≥ 80%** 才打 `[x]` |
| **模拟考与急救** | 照抄原题制造“我都会了”假象，或直接丢压轴偏题劝退 | 严格先出 **Paper 1（约 80% 跨章乱序高频核心母题 + 20% 个人错题换数变式）** 锁稳主干分，偏难/拓展题严控在可选 Paper 2+；附 **考前 12 小时 10 分钟速览 1 页纸** |

---

## 四阶段闭环架构

![Exam Prep Tutor 四阶段闭环架构](./docs/assets/workflow-loop.svg)

Skill 采用 **渐进式披露（Progressive Disclosure）** 架构：主文件 `SKILL.md` 从原版 16.3 KB 瘦身至约 8.6 KB（首载减负 47%），专注核心铁律、任务路由与考纲定界；各阶段细则按需从 `references/` 加载，避免答疑或批改时把整套教材编写规则全塞进上下文浪费 Token：

```text
skills/exam-prep-tutor/
├── SKILL.md                           # 核心铁律、按需路由表与阶段一考纲定界
└── references/
    ├── authoring-and-audit.md         # 9 条零基础教材编写标准 + 5 项交付前自洽审计
    ├── grading-and-mastery.md         # 按题号批改、三段式错题详讲、防掩盖变式与 80% 通关门控
    ├── review-and-mocks.md            # 间隔抽测、Paper 1 / Paper 2+ 组卷优先级与 1 页纸速览
    ├── handbook-template.md           # 英文 / 默认通用手册模板
    └── handbook-template.zh.md        # 中文考前通关手册模板
```

---

## 真实产物效果展示（脱敏通用学术示例）

所有讲义配图均为自动生成的清晰静态 SVG，直接与 Markdown 手册共存、离线可查、不依赖外部图床：

| 数理统计：MLE 内部驻点 vs 断崖边界极值 | 数据库：SQL 真实执行顺序与 `LEFT JOIN` 计数坑 |
| :---: | :---: |
| ![MLE 边界极值对比](./docs/assets/demo-mle-boundaries.svg) | ![SQL 执行顺序与左连接陷阱](./docs/assets/demo-sql-pipeline-leftjoin.svg) |

| 大学物理：牛顿环核心几何桥三步推导 | 端到端完整脱敏示例手册 |
| :---: | :---: |
| ![牛顿环几何推导](./docs/assets/demo-newton-rings-geometry.svg) | 点击查看 [**完整脱敏示例手册（含考纲表、勘误记录、正文讲义、无剧透自测、批改与防掩盖变式记录、1 页纸速览）**](./examples/Probability-Mini-Handbook-Demo.md) |

---

## 安装方法

本仓库遵循开放的 **Agent Skills (`SKILL.md`)** 目录规范，无任何平台私有工具锁死，支持主流 AI Agent 环境开箱即用。

### 方式一：通过 Skills CLI 一键安装（推荐）

```bash
npx skills add shibozhi4600-cyber/exam-prep-tutor
```

### 方式二：按平台手动安装

先克隆仓库，再将 `skills/exam-prep-tutor` 复制到对应工具的技能目录：

```bash
git clone https://github.com/shibozhi4600-cyber/exam-prep-tutor.git
```

| 平台 / Agent | 全局技能目录 | 项目级技能目录 |
| :--- | :--- | :--- |
| **Claude Code** | `~/.claude/skills/exam-prep-tutor/` | `.claude/skills/exam-prep-tutor/` |
| **Antigravity** | `~/.gemini/config/skills/exam-prep-tutor/` | `.agents/skills/exam-prep-tutor/` |
| **Codex CLI** | `~/.codex/skills/exam-prep-tutor/` | `.codex/skills/exam-prep-tutor/` |
| **Cursor / 其他支持 Agent Skills 的工具** | 复制至工具配置的全局 Skills 目录 | `.agents/skills/exam-prep-tutor/` |

> **使用建议**：将你存放某门课资料（考纲、往年真题 PDF、平时作业照片）的目录设为当前工作区，让 Agent 直接在磁盘上持续维护你的 `<课程名>考前通关手册.md` 与 `./assets/` 配图。

---

## 多语言与中文支持

- Skill 核心指令采用英文编写以保证跨模型指令遵循稳定性，但**输出严格跟随学习者语言**。
- 当你用中文提问时，Agent 会自动调用内置的 [`handbook-template.zh.md`](./skills/exam-prep-tutor/references/handbook-template.zh.md)，生成标准的 `<课程名>考前通关手册.md`（续学已有手册时自动保留原有文件名、题号与全部历史成绩）。

---

## 5 个开箱即用的高频指令

### 1. 从真题、大纲与平时作业从零建手册
```text
用 exam-prep-tutor 帮我备考这门课。目录里有考试提纲、近 4 年真题和本学期平时作业。
先按证据梳理考点（严格区分明确要求/明确不考/待确认并附出处），独立验算平时作业答案查错，再按章编写零基础考前通关手册，配上本地 SVG 示意图和无剧透自测题。
```

### 2. 分批提交答案或拍照批改
```text
批改一下第 2 章我先做的这几题：
C2-Q1：选 B
C2-Q2：[附手写推导照片]
C2-Q4：（第二步正负号有点拿不准）
批完顺便更新手册附录记录，针对错因给我出防掩盖变式题。
```

### 3. 专门审计教辅 / 作业参考答案勘误并补漏
```text
用 exam-prep-tutor 独立验算这份平时作业和参考解析，不要盲信红勾，把发现的印刷和逻辑错误记入勘误表；作业里出现但复习提纲没写的经典证明题，按同样零基础深度补进对应章节。
```

### 4. 跨会话无缝续学
```text
继续学我的《概率论》考前通关手册，先抽查 1–2 道到期的间隔复习错题，再接着往后学。
```

### 5. 考前冲刺出 Paper 1 模拟卷与 1 页纸速览
```text
手册所有章节都通关了。先按规则给我出一套 Paper 1（约 80% 跨章乱序高频母题 + 20% 我错题本换数变式），同时整理好考前 12 小时 10 分钟速览的 1 页纸表。
```

---

## 诚实的适用边界（Limitations）

- **高上下文与 Token 消耗**：这是针对硬核课程的深度系统自学工作流，不是“30 秒划重点”轻工具，强烈建议搭配长上下文、强推理与文件编辑能力的模型使用。
- **手写拍照批改与 SVG 质量受底层模型影响**：复杂几何光路图与潦草手写公式的识别精度取决于你当前接入的模型多模态能力。
- **拒绝凭空猜题**：如果不提供真实大纲、真题或作业，Skill 只会给出临时学习顺序并把考试事实标为未知，不会替你瞎编“必考题”。
- **推荐阅读器**：带 Mermaid、LaTeX 公式与本地相对路径 SVG 的手册，建议在 VS Code、Obsidian 或 Typora 中阅读。

---

## 实战演进来源

本 Skill 的每一条细则都不是纸上谈兵，而是经过物理、数理统计、数据库、离散数学与算法竞赛 5 门真实课程的完整备考实战、反复被模型坑过之后沉淀出的反幻觉与教学工程规范。完整演进记录见 [CHANGELOG.md](./CHANGELOG.md)。

## 开源协议

本项目基于 [MIT License](./LICENSE) 开源。
