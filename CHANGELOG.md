# Changelog

Notes on how `exam-prep-tutor` evolved while preparing for five courses (Physics, Mathematical Statistics, Database Systems, Discrete Mathematics, and Competitive Programming).

## [1.0.0] - 2026-12-29

### Added
- **Split reference files:** Slimmed down `SKILL.md` (from 16.3 KB to ~8.6 KB) and moved detailed phase rules into `references/authoring-and-audit.md`, `references/grading-and-mastery.md`, and `references/review-and-mocks.md` so each session only loads what it needs.
- **English and Chinese handbook templates:** Added `handbook-template.md` alongside `handbook-template.zh.md`, while keeping output matched to the learner's language.
- **Public repository files:** Added English and Chinese READMEs, MIT license, sample SVG diagrams, and a standalone sanitized demo handbook (`examples/Probability-Mini-Handbook-Demo.md`).

### Changed
- **Removed tool-specific references:** Replaced host-specific UI tool names with generic diagram guidance so the skill works across Claude Code, Antigravity, Codex CLI, Cursor, and other Agent Skills tools.
- **Generalized examples:** Replaced narrow course-specific patches with general rules that work across different subjects.
- **Removed duplicated rules:** Cleaned up instructions that were repeated across `SKILL.md` and the handbook template.

## [0.x] - Early Iterations

Key issues fixed during live course prep before the `1.0.0` release:
- **Checking homework answers independently:** Added after finding repeated typos and logic mistakes in printed homework keys and third-party study guides.
- **Avoiding coincidental passes on retests:** Avoids symmetric or degenerate test inputs where a wrong step still gives the right final number.
- **Pre-delivery beginner check:** Catches unexplained notation shifts, one-line summary shortcuts in added homework topics, and gaps between chapter explanations and quiz questions.
- **Baseline mock paper first:** Generates a shuffled core + past-mistake baseline mock before optional hard/edge-case sets.
- **No ASCII diagrams:** Replaced text-art figures with local static SVG files under `./assets/<course>/`.
