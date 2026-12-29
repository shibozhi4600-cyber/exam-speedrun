# Exam Speedrun (`exam-prep-tutor` Agent Skill)

[![Agent Skill](https://img.shields.io/badge/Agent_Skill-exam--prep--tutor-2563eb?style=flat-square)](#installation)
[![License: MIT](https://img.shields.io/badge/License-MIT-059669?style=flat-square)](./LICENSE)
[![Language](https://img.shields.io/badge/Output_Language-Matches_Your_Prompt-7c3aed?style=flat-square)](#language-support)

An Agent Skill for studying from real course materials. Give it your past papers, syllabus, homework sets, and notes—it checks what is actually tested, verifies homework answer keys for mistakes, writes a self-contained study handbook for beginners, and tracks your grading, retests, and mock exams in one Markdown file.

[中文文档 (默认 README)](./README.md) · [Sample Handbook](./examples/Probability-Mini-Handbook-Demo.md) · [Skill Source](./skills/exam-prep-tutor/SKILL.md)

---

## Why Use This Instead of a Regular Chat?

When you just ask an AI to "summarize my notes and quiz me," the same issues tend to show up after a few sessions:

| Common Issue | Regular Chat | With `exam-prep-tutor` |
| :--- | :--- | :--- |
| **Guessing the exam scope** | Assumes any topic missing from past papers won't be tested | Splits topics into **Required**, **Excluded**, and **Unconfirmed** with citations; "not observed in sample" never means skip |
| **Trusting bad answer keys** | Copies printed homework answers or checkmarks even when they are wrong | Re-works calculations and proofs independently and lists verified errors it catches |
| **Skipping the "why"** | Hands out formulas to memorize and skips intermediate steps | Explains the idea in plain language, derives core formulas in 2–5 steps, and separates what to understand, what to re-derive, and what is given on the exam sheet |
| **Broken ASCII diagrams** | Draws misaligned text diagrams for geometry or data flow | Bans ASCII diagrams; saves clean static SVG files in `./assets/` and embeds them directly in the handbook |
| **Shallow grading & lost progress** | Gives a quick right/wrong answer and forgets past mistakes in the next chat | Saves everything in one Markdown file with stable question IDs (`C2-Q5`); keeps first attempts separate from retries, explains every error step by step, retests weak points with fresh numbers, and marks a chapter done only when all items are graded, weak points are solved without hints, and score is `>= 80%` |
| **Unhelpful practice papers** | Repeats old quiz questions verbatim or dumps obscure hard problems first | Builds a shuffled exam-style baseline paper first (~80% core topics across chapters + ~20% fresh variations of your past mistakes), leaves stretch problems for optional Paper 2+, and maintains a 1-page pre-exam review sheet |

---

## How It Works

![Exam Prep Tutor 4-Step Workflow](./docs/assets/workflow-loop.svg)

To save context tokens, the instructions are split by stage. The main `SKILL.md` (~8.6 KB) covers the core rules, routing, and exam scope check; the detailed rules in `references/` are loaded only when needed:

```text
skills/exam-prep-tutor/
├── SKILL.md                           # Core rules, routing & Stage 1 scope check
└── references/
    ├── authoring-and-audit.md         # Chapter writing rules + pre-delivery checklist
    ├── grading-and-mastery.md         # Grading by ID, error walkthroughs, retests & completion rules
    ├── review-and-mocks.md            # Spaced review, mock paper priority & 1-page cheat sheet
    ├── handbook-template.md           # English / default handbook template
    └── handbook-template.zh.md        # Chinese handbook template
```

---

## Sample Output

Diagrams are saved as plain local SVG files right next to your handbook so they work offline without external image hosting:

| Statistics: Interior vs. Boundary Maximum Likelihood | Databases: SQL Execution Order & `LEFT JOIN` |
| :---: | :---: |
| ![MLE Interior vs Boundary](./docs/assets/demo-mle-boundaries.svg) | ![SQL Pipeline and LEFT JOIN](./docs/assets/demo-sql-pipeline-leftjoin.svg) |

| Physics: Deriving Newton's Rings from Geometry | Full Sample Handbook |
| :---: | :---: |
| ![Newton's Rings Geometry](./docs/assets/demo-newton-rings-geometry.svg) | See [**Sample Handbook (Statistics excerpt)**](./examples/Probability-Mini-Handbook-Demo.md) for the scope table, answer-key errata, chapter text, quiz, graded mistake log, and 1-page review sheet. |

---

## Installation

This repo follows the standard Agent Skills (`SKILL.md`) layout and works across major AI coding agents with no tool-specific lock-in (installs the `exam-prep-tutor` skill).

### Option 1: Skills CLI (Recommended)

```bash
npx skills add shibozhi4600-cyber/exam-speedrun
```

### Option 2: Manual Copy

Clone the repo and copy `skills/exam-prep-tutor` into your agent's skills folder:

```bash
git clone https://github.com/shibozhi4600-cyber/exam-speedrun.git
```

| Tool | Global Path | Project Path |
| :--- | :--- | :--- |
| **Claude Code** | `~/.claude/skills/exam-prep-tutor/` | `.claude/skills/exam-prep-tutor/` |
| **Antigravity** | `~/.gemini/config/skills/exam-prep-tutor/` | `.agents/skills/exam-prep-tutor/` |
| **Codex CLI** | `~/.codex/skills/exam-prep-tutor/` | `.codex/skills/exam-prep-tutor/` |
| **Cursor / Other Agent Skills tools** | Copy into your configured global skills folder | `.agents/skills/exam-prep-tutor/` |

> **Tip:** Open the folder containing your course files (syllabus, past papers, homework photos) as your workspace so the agent can create and update your handbook Markdown file and `./assets/` diagrams on disk.

---

## Language Support

The skill rules are written in English, while **all output matches the language you write in**:
- Ask in **English** -> creates `<Course>-Exam-Prep-Handbook.md` using [`handbook-template.md`](./skills/exam-prep-tutor/references/handbook-template.md).
- Ask in **Chinese** -> creates `<课程名>考前通关手册.md` using [`handbook-template.zh.md`](./skills/exam-prep-tutor/references/handbook-template.zh.md).
- Ask in **any other language** -> adapts headings, labels, and explanations to your language.

---

## Example Prompts

You don't need special commands—just talk normally:

**1. Start a new course from your materials**
```text
Use exam-prep-tutor for this course. The folder has my syllabus, 4 past exams, and this term's homework.
Check the exam scope first, verify the homework answers for mistakes, and build a beginner-friendly study handbook.
```

**2. Submit a few answers or a handwritten photo for grading**
```text
Grade my Chapter 2 answers so far:
C2-Q1: B
C2-Q2: [photo of handwritten work]
C2-Q4: Not sure about the sign in step 2
```

**3. Check a homework key or study guide for mistakes**
```text
Use exam-prep-tutor to re-check this homework set and its answer key. Log any errors you find, and add explanations for the homework proofs that aren't in the short review outline.
```

**4. Pick up where you left off**
```text
Resume my Statistics study handbook.
```

**5. Generate a mock exam and final review sheet**
```text
I've finished all the chapters in my handbook. Put together a mock exam and update the 1-page pre-exam review sheet.
```

---

## Things to Keep in Mind

- **Uses more tokens than a quick Q&A:** It is meant for studying a full course properly rather than a 30-second summary. It works best with strong reasoning models that have a large context window and file editing tools.
- **Handwriting & SVG quality depend on the model:** Reading messy handwritten math or drawing complex geometry depends on your underlying model's vision and layout ability.
- **Needs real source files to judge exam scope:** If you only have notes and no syllabus or past papers, it will suggest a study order and leave exam details marked as unknown rather than guessing.
- **Markdown viewer:** Handbooks use LaTeX math, Mermaid flowcharts, and local SVG images, so they read best in VS Code, Obsidian, or Typora.

---

## Background & License

These rules were refined while preparing for five real courses (Physics, Mathematical Statistics, Database Systems, Discrete Mathematics, and Competitive Programming). See [CHANGELOG.md](./CHANGELOG.md) for notes.

Released under the [MIT License](./LICENSE).
