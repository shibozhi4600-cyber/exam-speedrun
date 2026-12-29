# Self-Study Handbook Template (English / Default)

Use this structure when creating `<Course>-Exam-Prep-Handbook.md`. Adapt headings, status labels, and wording to the learner's language if non-English (for Chinese, use [handbook-template.zh.md](./handbook-template.zh.md)). For full pedagogical and audit rules, follow [authoring-and-audit.md](./authoring-and-audit.md).

````markdown
# <Course Name> Exam Prep Handbook

> **Resume Position:** <Current chapter & question ID> · <Exact next task or open clarification>
>
> **Authoring Progress:** <Completed scope; if unfinished, name the next unwritten section>
>
> **How to Use:** Read chapters in roadmap order and submit quiz answers in partial batches anytime (e.g., `C1-Q1 ..., C1-Q3 ... (unsure)`). Show intermediate steps; handwritten derivations, code, or diagrams can be submitted as photos.

---

## 1. Exam Scope & Evidence

**This Sitting:** <Formats, marks, time limit, open/closed book status, and source citations; mark missing facts as Unconfirmed>

**Course Conventions:** <Textbook, notation conventions, sign/direction rules, grading criteria, and changes vs. prior years>

| Topic | Current Status & Source | Papers Seen / Complete Papers | Past Question IDs & Marks | Learning Objective & Chapter |
| :--- | :--- | :---: | :--- | :--- |
| <Topic> | <Required / Excluded / Unconfirmed + citation> | <n / N or insufficient sample> | <Year, Q#, marks> | <Independent exam task, CX> |

**Gaps, Conflicts & Verified Errata:** <List incomplete/fragmentary papers separately; flag conflicting sources; record any independently verified errors found in homework keys or study guides. "Not observed in sample" never proves exclusion.>

---

## 2. Learning Roadmap & Mastery Progress

```mermaid
flowchart LR
    C1["C1: Foundations"] --> C2["C2: Core Applications"]
```

| Status | Chapter & Quiz | Prerequisites & Core Objective | Graded / Total | First Attempt / Graded Marks | Retest / Review |
| :---: | :--- | :--- | :---: | :---: | :--- |
| [ ] | [C1 Title](#study-c1) · [Quiz](#study-c1-quiz) | Prereq: None; Goal: <Core exam skill> | 0 / N | Pending | — |

---

<a id="study-c1"></a>
# Chapter 1 (C1): <Chapter Title>

> **Chapter Role:** <Motivate from the problem left unsolved by prior material; cite corresponding exam topics, formats, and sources>

## 1.1 Concrete Problem & Core Concepts
<Introduce via a concrete scenario. Define every new term, acronym, and symbol on first use; explicitly contrast overloaded terms/symbols side-by-side.>

## 1.2 Mechanism, Derivations & Conditions
<Explain why the core mechanism works, give concise 2–5 step derivations, separate fundamental laws / derived results / exam-supplied constants, unpack any chained-operator shorthand into concrete step-by-step data flow first, and include a quick sanity check. Embed clean static SVG figures under `./assets/<course-slug>/` whenever spatial or structural intuition helps (no ASCII art).>

## 1.3 Exam-Ready Walkthrough
<Problem & source -> identify cues -> choose method -> step-by-step solution & marking points -> sanity check & short executable checklist.>

## 1.4 Common Traps & Right-vs-Wrong Contrast
<Visually separate valid forms from common illegal/hybrid errors, why they fail, and how to catch them in 2 seconds.>

<a id="study-c1-quiz"></a>
## 1.5 Chapter 1 (C1) Mastery Quiz (N items, M marks)

> Submit partial batches anytime using stable IDs (e.g., `C1-Q1 ..., C1-Q2 ... (unsure)`). Show intermediate steps.

1. **C1-Q1** (<Format>, <Marks>, <Exam source or Original practice>) <Full problem prompt>
2. **C1-Q2** (<Format>, <Marks>, <Exam source or Original practice>) <Full problem prompt>

---

## Appendix: Personal Mistake & Mastery Log

### C1 Attempts & Independent Verification

| Item ID | First Attempt / Max | Error Cause, Uncertainty & Prevention Cue | Retries & Independent Verification | Next Review |
| :--- | :---: | :--- | :--- | :--- |
| C1-Q1 | <Score> | <Mastered or exact weak point> | <Pending / Hinted / Cleared independently + score> | <Due timing or Done> |

**Pending Verification Variations:** <Link to original item ID; store full prompt and marks without solutions>

### One-Page Pre-Exam Cheat Sheet (Last-12h / 10-Min Scan)

- **High-Frequency Formulas & Fragile Conventions:** <Minimal chapter-by-chapter essentials prone to exam-day blanking>
- **Personal Redline Checklist & 2-Second Sanity Checks:** <Distilled directly from the mistake log above>
````

## Template Maintenance Notes

- Replace placeholders, chapter IDs (`C1`, `C2`, ...), and anchors (`#study-cx`, `#study-cx-quiz`) to match actual course structure; place the Appendix after all chapters. Omit the Mermaid roadmap only if chapters have no dependency order.
- Keep one row per graded original question ID. Record first-attempt scores in the first column and log retries, retests, and spaced reviews separately. Leave table headers intact before grading begins.
- Remove all template placeholders and run the 5-point self-consistency audit in [authoring-and-audit.md](./authoring-and-audit.md) before delivery.
