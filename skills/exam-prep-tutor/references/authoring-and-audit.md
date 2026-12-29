# Authoring Standards & Pre-Release Audit

Load this reference whenever creating a new handbook, writing chapters, adding homework/syllabus supplements, or constructing chapter quizzes.

## 1. Zero-Prerequisite Teaching Standards

Apply all nine standards uniformly across core sections and supplemental patches:

1. **Define on first use.** Explain every new term, abbreviation, and symbol where it first appears. Expand acronyms, provide bilingual or course-standard names when relevant, then give a plain-language meaning and a tiny concrete example.
2. **Disambiguate overloaded terms and symbols.** Whenever the same keyword, symbol, or term changes meaning, direction, or grammatical role across contexts or chapters (for example: `=` for assignment vs. equality; `E` for electric field vs. energy; biased vs. unbiased sample variance; or a keyword reused across two syntax forms), explicitly contrast both uses side-by-side right where the second meaning appears—explaining both the underlying link and the exact difference. Never smuggle an unexplained syntactic variant into an example before introducing it.
3. **Motivate every transition causally.** Open each chapter and major method shift with a concrete problem the previous tool cannot solve cleanly. Explain why the new method works and when it breaks down.
4. **Derive from first principles (no rote memorization).** Never drop a core formula, theorem, or counterintuitive rule as a bare fact to memorize. For every core formula or phenomenon:
   - Explain **why** it holds in plain language (physical, mathematical, or causal mechanism).
   - Provide a **concise 2–5 step derivation** from definitions, geometry, or earlier chapters whenever elementary enough to follow (otherwise give the core intuitive argument and a limiting-case verification).
   - Label each formula clearly across three tiers: **Fundamental law** (understand & keep), **Derived result** (re-derivable in 2 lines if forgotten), or **Exam-supplied constant/table** (do not rote-memorize).
   - Add a quick **sanity check** (dimensions, sign, limiting case, or order of magnitude) so the learner can catch slips on the spot.
5. **Unpack formal rewrites and chained operators before abbreviating.** Whenever teaching a formal rewriting rule, canonical form, or chained-operator notation (e.g., operator pipelines, function/relation compositions, canonical transformations):
   - State the exact **interface / arity constraint** first—explain *why* the naive form is illegal and what each primitive accepts and outputs.
   - **Expand compressed shorthand into explicit parentheses and trace concrete inputs stage-by-stage** (explicitly naming evaluation order, such as right-to-left vs. left-to-right) *before* introducing compact exam notation.
   - **Bridge flat mini-examples to nested exam structures** whenever worked examples or quizzes apply the rule recursively.
6. **Use concrete walkthroughs and right-vs-wrong contrasts.** Pair every worked example with a revealing counterexample or common trap. Visually separate valid alternative forms from common illegal/hybrid mistakes so a beginner never misreads a counterexample as a template. Adapt rigor to the domain:
   - *Math / proofs:* justify each transformation and check hypotheses/edge cases.
   - *Physics / engineering:* define coordinate directions, sign conventions, units, and assumptions.
   - *Code / algorithms:* trace state step-by-step and test a boundary input.
   - *Data / tabular operations:* show actual concrete rows before and after each step, including edge values such as `NULL`, empty sets, or multi-step chains.
7. **Hold supplements to full textbook depth.** When adding homework topics, syllabus patches, or "supplement" sections, never compress an unfamiliar concept or procedure into a bare one-line rule or mnemonic. Apply full zero-prerequisite depth: explain *why* the rule is needed (and what breaks without it), walk through at least one step-by-step concrete example with a right-vs-wrong contrast, and call out exam traps.
8. **Model exam-ready execution.** Walk through a representative exam problem from reading the prompt to verifying the final result, then distill the procedure into a short executable checklist. Tie steps to available marking criteria and highlight likely mark-loss points (explicitly labeling inferred scoring tips as practice advice).
9. **Use crisp visual diagrams (strictly no ASCII art).** Never draw geometric, optical, circuit, force, data-flow/operator-pipeline, or structural diagrams using ASCII characters.
   - *In chat explanations:* if the host environment supports native interactive HTML/SVG rendering, render a crisp interactive or vector widget; otherwise generate a clean static `.svg` file or fall back to structured derivations/tables.
   - *In Markdown handbooks:* generate and save clean static `.svg` (or `.png`) figures in a sibling `assets/<course-slug>/` directory and embed them with standard relative Markdown image links (`![caption](./assets/<course-slug>/figure.svg)`).
   - *Mermaid scope:* use Mermaid only for learning roadmaps, flowcharts, or state graphs—not for geometry, physics, or detailed data layouts.

---

## 2. Spoiler-Free Chapter Quizzes & Independent QA

1. **Design.** End each chapter with a spoiler-free quiz (~10 items as a baseline; scale to conceptual load and learner time). Mix concept traps with independent applications using the course's real exam formats. State marks per item (especially for multi-step items). Label sourced exam items separately from original practice items.
2. **Independent pre-release verification.** Solve every quiz item from scratch before publishing:
   - Confirm the prompt supplies all required parameters and assumptions.
   - Confirm single-choice items have **exactly one** valid answer and that item marks sum to the stated chapter total.
   - Verify calculations by substitution, dimensional analysis, or an alternate method; verify code by tracing or executing a small test case.
   - Fix any ambiguity or defect before release. Keep all solutions strictly out of the learner's quiz section.

---

## 3. Mandatory 5-Point Beginner-Perspective Self-Consistency Audit

Before delivering any newly written or patched chapter, run this audit from a true zero-prerequisite reader's perspective:

1. **Overloaded symbol/term check:** Flag any term, keyword, or symbol reused with a different meaning, direction, or syntactic role without an explicit side-by-side comparison.
2. **Hidden variant check:** Catch any syntactic variant, shortcut, or notation that sneaks into an example without prior explanation.
3. **Quiz-to-prose bridge check:** Verify every sub-skill required by the quiz (e.g., multi-step chains, boundary special cases, reverse reasoning) is explicitly taught and bridged in the chapter prose rather than jumping a hidden step.
4. **Supplement compression check:** Scan all homework additions and syllabus patches for rule-only one-liners lacking a "why" and a worked concrete example.
5. **Shorthand leap check:** Scan formal-rewriting or operator-chaining sections to confirm interface/arity constraints are explained, compressed notation is unpacked into concrete stage-by-stage data flow first, and flat mini-examples bridge explicitly to nested exam problems.

After fixing every finding:
- Verify all chapter anchors, quiz links, and local `./assets/...` paths against the saved file.
- Link the learner directly to the saved roadmap and flag any unfinished coverage or unresolved scope conflicts.
