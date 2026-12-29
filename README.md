# Exam Prep Tutor

[![Agent Skill](https://img.shields.io/badge/Agent_Skill-SKILL.md-2563eb?style=flat-square)](#installation)
[![License: MIT](https://img.shields.io/badge/License-MIT-059669?style=flat-square)](./LICENSE)
[![Language: Adaptive](https://img.shields.io/badge/Output_Language-Adaptive_(EN%2FZH%2FAny)-7c3aed?style=flat-square)](#language-support)

**An evidence-first, stateful Agent Skill that turns past papers, syllabi, homework sets, and notes into a zero-prerequisite self-study handbook with closed-loop grading, anti-masking retests, and exam-faithful mocks.**

[中文文档 (README_CN.md)](./README_CN.md) · [Live Sanitized Demo](./examples/Probability-Mini-Handbook-Demo.md) · [Skill Definition](./skills/exam-prep-tutor/SKILL.md)

---

## Why Not Just Ask an LLM to "Help Me Study"?

Most AI study prompts collapse under real exam pressure: they invent syllabus boundaries, blindly trust typo-ridden answer keys, dump bare formulas to memorize, give one-line corrections, and forget your weak spots the moment a chat gets long.

**`exam-prep-tutor`** treats exam preparation as a **stateful, evidence-driven engineering loop** stored in a single Markdown handbook:

| Dimension | Generic "Help Me Study" Prompt | `exam-prep-tutor` Skill |
| :--- | :--- | :--- |
| **Exam Scope** | Guesses what might be tested; silently drops unseen syllabus items | Separates **Required / Excluded / Unconfirmed** with explicit citations; *"Not observed in sample"* never implies exclusion |
| **Homework & Keys** | Trusts printed solutions and red checkmarks blindly | Independently verifies calculations and proofs; logs verified errata in answer keys and study guides |
| **Explanations** | Drops formulas as mnemonics ("just memorize it") and skips steps | First-principles 2–5 step derivations, side-by-side disambiguation of overloaded symbols, unpacked data-flow traces, and 2-second sanity checks |
| **Visual Intuition** | Broken ASCII art that misleads spatial or structural reasoning | Strictly **zero ASCII art**; generates crisp, embedded static SVG diagrams (or native interactive widgets where supported) |
| **Grading & Mastery** | Gives bare right/wrong answers; forgets past errors next turn | Tracks every item by stable ID (`C2-Q5`), separates first attempt from retests, issues **anti-masking fresh variations**, and enforces a **3-condition `>= 80%` mastery gate** |
| **Pre-Exam Mocks** | Spams obscure hard problems or repeats memorized quiz items | Strictly builds **Paper 1** first (**~80% shuffled core archetypes + ~20% fresh variations of your own mistakes**), keeping stretch/edge-case sets in optional Paper 2+, plus a **1-page last-12h cheat sheet** |

---

## How the 4-Stage Closed Loop Works

![Exam Prep Tutor 4-Stage Closed Loop](./docs/assets/workflow-loop.svg)

Under the hood, the skill follows **progressive disclosure**: `SKILL.md` stays lean (~8.6 KB vs. a 16.3 KB monolith—47% smaller on initial trigger) as the router, invariant layer, and scope protocol, loading deep workflows from `references/` only when needed:

```text
skills/exam-prep-tutor/
├── SKILL.md                           # Core invariants, task router & Stage 1 scope audit
└── references/
    ├── authoring-and-audit.md         # Zero-prerequisite writing standards + 5-point self-consistency audit
    ├── grading-and-mastery.md         # Grading by ID, full wrong-answer walkthroughs, anti-masking retests & mastery gate
    ├── review-and-mocks.md            # Spaced retrieval, Paper 1 vs Paper 2+ mock priority & 1-page cheat sheet
    ├── handbook-template.md           # English / default handbook template
    └── handbook-template.zh.md        # Chinese handbook template
```

---

## Visual Output Showcase

Instead of broken ASCII boxes, the skill generates clean, self-contained vector diagrams stored alongside your handbook (`./assets/<course>/`) and pairs every diagram with right-vs-wrong contrasts and exam sanity checks.

| Statistics: MLE Interior vs. Boundary Traps | Databases: SQL Execution Order & `LEFT JOIN` |
| :---: | :---: |
| ![MLE Interior vs Boundary](./docs/assets/demo-mle-boundaries.svg) | ![SQL Pipeline and LEFT JOIN](./docs/assets/demo-sql-pipeline-leftjoin.svg) |

| Physics: Newton's Rings Geometric Bridge | Complete Sanitized Mini-Handbook |
| :---: | :---: |
| ![Newton's Rings Geometry](./docs/assets/demo-newton-rings-geometry.svg) | See [**Probability Mini-Handbook Demo**](./examples/Probability-Mini-Handbook-Demo.md) for a full end-to-end sample (scope table, errata audit, chapter prose, spoiler-free quiz, graded mistake log, anti-masking variation, and 1-page cheat sheet). |

---

## Installation

`exam-prep-tutor` follows the open **Agent Skills (`SKILL.md`)** directory standard and works with no vendor lock-in across major AI coding & agent environments.

### Option 1: Skills CLI (Recommended)

```bash
npx skills add shibozhi4600-cyber/exam-prep-tutor
```

### Option 2: Manual Installation by Platform

Clone the repository once, then copy `skills/exam-prep-tutor` into your agent's skills directory:

```bash
git clone https://github.com/shibozhi4600-cyber/exam-prep-tutor.git
```

| Platform / Agent | Global Skills Path | Project-Local Path |
| :--- | :--- | :--- |
| **Claude Code** | `~/.claude/skills/exam-prep-tutor/` | `.claude/skills/exam-prep-tutor/` |
| **Antigravity** | `~/.gemini/config/skills/exam-prep-tutor/` | `.agents/skills/exam-prep-tutor/` |
| **Codex CLI** | `~/.codex/skills/exam-prep-tutor/` | `.codex/skills/exam-prep-tutor/` |
| **Cursor / Open-Standard Agents** | Copy `skills/exam-prep-tutor/` into your configured Agent Skills folder | `.agents/skills/exam-prep-tutor/` |

> **Tip:** Open your course materials folder (PDFs, past papers, syllabi, homework photos) as the active workspace so the agent can create and update your handbook Markdown file and `./assets/` diagrams persistently on disk.

---

## Language Support

The skill core is written in English for clean cross-model instruction following, while **output strictly adapts to the learner's language**:
- Prompt in **English** -> produces `<Course>-Exam-Prep-Handbook.md` using [`handbook-template.md`](./skills/exam-prep-tutor/references/handbook-template.md).
- Prompt in **Chinese** -> produces `<课程名>考前通关手册.md` using [`handbook-template.zh.md`](./skills/exam-prep-tutor/references/handbook-template.zh.md).
- Prompt in **any other language** -> automatically adapts all headings, status labels, explanations, and templates to your language and course notation.

---

## 5 Ready-to-Use Prompts

### 1. Build a Handbook from Past Papers, Syllabus & Homework
```text
Use exam-prep-tutor. Here are my course syllabus, 4 past final papers, and this semester's homework PDFs.
First audit the exam scope, separate Required / Excluded / Unconfirmed topics with exact citations, independently verify the homework solutions for errors, and then build a zero-prerequisite self-study handbook with embedded SVG diagrams and spoiler-free chapter quizzes.
```

### 2. Submit a Partial Batch or Handwritten Photo for Grading
```text
Grade my Chapter 2 answers:
C2-Q1: B
C2-Q2: [attached photo of my derivation]
C2-Q4: (unsure about the sign convention in step 2)
Update my handbook progress and give me fresh verification variations for anything I missed.
```

### 3. Audit a Suspect Homework Key or Study Guide
```text
Use exam-prep-tutor to audit this homework answer key against our textbook definitions. Do not trust the red checkmarks—verify every step independently, log any errata into the handbook, and add full zero-prerequisite explanations for the homework proofs that weren't in the short review outline.
```

### 4. Resume a Course Across Sessions
```text
Resume my Statistics exam prep handbook. Run any due spaced-review checks first, then continue from where I left off.
```

### 5. Final-Sprint Mock Paper & 1-Page Cheat Sheet
```text
I have passed all chapters in my handbook. Build Paper 1 (shuffled exam-faithful baseline: ~80% high-frequency core archetypes + ~20% fresh variations of my past mistakes) and update my One-Page Pre-Exam Cheat Sheet for a 10-minute final review.
```

---

## Honest Limitations & Best Practices

- **High context & token budget by design:** This is a deep, textbook-grade mastery workflow, not a 10-second summary prompt. It performs best on strong reasoning models with large context windows and file-editing tools.
- **Vision & diagram quality depends on the host model:** Grading handwritten derivations from photos and generating complex SVG geometry rely on your underlying model's multimodal and vector-layout capability.
- **Garbage in, garbage out on scope:** The skill intentionally refuses to hallucinate what your professor will test. Supplying real past papers, the current syllabus, and homework sets unlocks its full value.
- **Markdown rendering:** Handbook anchors, Mermaid roadmaps, LaTeX math, and local SVG images render best in VS Code (with Markdown Preview Enhanced / GitHub preview), Obsidian, Typora, or GitHub.

---

## Battle-Tested Origin

Every rule in `exam-prep-tutor`—from refusing to trust red checkmarks in homework keys to unpacking chained-operator notation before shorthand and enforcing anti-masking variations—was distilled from real end-to-end exam prep across five STEM courses (Physics, Mathematical Statistics, Database Systems, Discrete Mathematics, and Competitive Programming). See [CHANGELOG.md](./CHANGELOG.md) for the evolution log.

## License

Released under the [MIT License](./LICENSE).
