# Changelog

All notable refinements to `exam-prep-tutor` are documented here. Every core rule evolved directly from failure modes encountered during full-course exam preparation across Physics, Mathematical Statistics, Database Systems, Discrete Mathematics, and Competitive Programming.

## [1.0.0] - 2026-12-29

### Added
- **Progressive Disclosure Architecture:** Refactored monolithic `SKILL.md` (16.3 KB) into a lean ~8.6 KB router & scope layer with on-demand reference protocols (`authoring-and-audit.md`, `grading-and-mastery.md`, `review-and-mocks.md`).
- **Bilingual Template Support:** Added standalone English (`handbook-template.md`) and Chinese (`handbook-template.zh.md`) handbook templates while keeping the skill output strictly language-adaptive.
- **Open-Source Release Package:** Added bilingual documentation (`README.md`, `README_CN.md`), MIT License, architecture & concept SVG showcase assets, and a fully sanitized end-to-end mini-handbook demo (`examples/Probability-Mini-Handbook-Demo.md`).

### Changed
- **Platform Independence:** Replaced host-specific interactive UI tool names with capability-agnostic visual diagram guidance so the skill works cleanly across Claude Code, Antigravity, Codex CLI, Cursor, and other Agent Skills runtimes.
- **Generalization:** Abstracted course-specific patch examples into domain-general teaching standards (overloaded-symbol disambiguation, unpacked data-flow traces before shorthand, equal depth for homework supplements) so the skill transfers cleanly across STEM and non-STEM subjects.
- **DRY Cleanup:** Removed triple-duplicated audit and formatting instructions across `SKILL.md` and handbook templates.

## [0.x] - Pre-Release Battle-Testing Highlights

Key failure modes fixed during multi-course live use before the `1.0.0` open-source release:
- **Homework & Key Auditing:** Added mandatory upfront homework collection and independent verification after discovering dozens of printing and logic errors in printed homework keys and third-party study guides.
- **Anti-Masking Variations:** Prohibited degenerate/symmetric test inputs during retests after noticing wrong steps occasionally yielded coincidentally correct answers.
- **5-Point Beginner Self-Consistency Audit:** Added pre-delivery checks for unexplained notation shifts, compressed supplement one-liners, and quiz-to-prose skill gaps.
- **Paper 1 Mock Priority:** Enforced an ~80% shuffled core + ~20% mistake-variation baseline paper before optional stretch papers to prevent burnout and cure early-chapter forgetting.
- **Zero ASCII Art Policy:** Banned ASCII geometry/data-flow diagrams in favor of clean static SVG assets saved under `./assets/<course>/`.
