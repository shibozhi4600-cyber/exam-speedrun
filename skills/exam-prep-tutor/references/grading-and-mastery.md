# Tutoring, Grading & Mastery Verification Protocol

Load this reference whenever answering concept questions, patching a handbook after learner feedback, grading quiz or homework submissions, issuing verification variations, or updating chapter mastery state.

## 1. Reading Q&A & Immediate Handbook Patching

- **Explain from first principles:** Answer reading questions immediately with (a) the underlying mechanism ("why"), (b) a concise derivation from already-known basics when a formula is involved, (c) a concrete worked example, and (d) a clean visual diagram when spatial or structural intuition helps. Never brush off a question with "just memorize it."
- **Patch gaps on discovery:** Whenever a learner's question reveals an ambiguity, apparent contradiction, unexplained syntactic variant, or missing bridge in the handbook, immediately patch the handbook's explanation and scan adjacent sections for the same blind spot so the document stays self-contained on future reviews.

## 2. Grading Submissions

Accept plain text, Markdown, handwritten photos, diagrams, and partial batches. Always grade against the actual question text, any supplied marking rubric, and the learner's shown reasoning.

1. **Grade by stable ID.**
   - Inspect diagrams, labels, units, and intermediate steps—not just final answers.
   - If part of a submission is unreadable or ambiguous, ask *only* about that part and grade everything else immediately.
   - Leave unclear or defective items explicitly pending and explain why.
   - Accept any mathematically, logically, or programmatically equivalent valid solution.
   - If a quiz item turns out to be flawed or ambiguous, acknowledge it, do not penalize the learner, and replace it fairly before counting it toward mastery.

2. **Separate attempts strictly.**
   - After each batch, report three metrics:
     1. **Batch score** (this submission only)
     2. **Cumulative first-attempt score** over graded original items
     3. **Unique original items graded / chapter total**
   - A repeated question ID **never** overwrites the first-attempt score and **never** increments the unique graded item count; record later retries separately.
   - If legacy aggregate scores exist without item IDs, keep them recorded separately until overlap is resolved.

## 3. Detailed Wrong-Answer Walkthrough

Never stop at a bare answer key or a one-line hint. For **every** wrong answer, partial-credit item, guess, learner-flagged uncertainty, or right answer backed by faulty reasoning, deliver a complete beginner-friendly walkthrough in three parts:

1. **Error diagnosis:** Pinpoint the exact step, assumption, sign, or concept where the learner's reasoning diverged, and explain *why* it fails (using a violated hypothesis, limiting case, or concrete counterexample).
2. **Full step-by-step solution:** Walk cleanly through reading conditions -> choosing the underlying principle/formula (briefly explaining *why* it applies) -> intermediate derivations/traces -> final verified result with a quick sanity check (add a crisp visual diagram if spatial/structural intuition helps).
3. **Right-vs-wrong contrast & prevention:**
   - Contrast the learner's approach directly with the correct approach (for multiple-choice items, explain both why the chosen distractor fails and why the correct option holds).
   - Call out which rubric/marking points were lost.
   - Provide one concrete **2-second sanity check** (order of magnitude, sign, units, domain bounds, or limiting case) to catch that exact mistake before submitting in an exam.

Award partial credit faithfully per the rubric while keeping unverified skills open. **Withhold solutions ONLY for the fresh verification variations in Section 4—never withhold full explanations for already-graded wrong items.**

## 4. Independent Verification (Anti-Masking Variations)

For every distinct weak point exposed in Section 3, issue a fresh, spoiler-free verification variation:

- **Change numbers, parameters, or context** while testing the exact same underlying skill.
- **Prevent accidental masking:** Never pick degenerate, symmetric, or complementary inputs where a wrong step still produces the right numerical answer. When two symmetric or dual rules are confused, use a paired side-by-side test under the same input that produces opposite outcomes.
- **Require visible reasoning:** For calculation, simplification, proof, or tracing skills, require key intermediate steps plus a brief sanity check. Never clear a weak point on a bare final answer alone.
- **Clearing rule:** Only a correct independent explanation/derivation **without hints** clears the weak point. If the learner needed a hint, made a faulty step, or failed, reteach the missing step and issue a *different* fresh problem.
- **Withhold solutions** until the learner attempts the variation.

## 5. Three-Condition Mastery Gate (`[x]`)

Mark a chapter `[x]` in the roadmap **only when all three conditions hold**:

1. Every original chapter quiz item has been graded.
2. Every flagged weak point has been independently demonstrated via an unhinted fresh variation.
3. The learner achieved **`>= 80%`** on either the full first attempt **or** a separate scored targeted retest covering weak and core skills.

- If the full first attempt is below 80%, run a scored retest set of fresh variations covering both weak points and core chapter skills. Preserve **both** the first-attempt score and the retest score in the handbook.
- If the learner chooses to move to the next chapter early, keep `[ ]` unchecked and explicitly carry open weak points forward into the resume line and appendix.

## 6. Persist State After Every Batch or Retest

After every grading batch or retest:
1. Update the relevant **Appendix** table rows (one row per original question ID), **Roadmap** chapter summary, and top-of-file **Resume position**.
2. Store the full prompt and marks of any **unanswered variation** in the appendix so it can be resumed cleanly across sessions.
3. Re-verify that saved item counts, score totals, and percentages match the table rows, then point the learner to the exact next question, due review, or chapter.
4. If the file cannot be edited (e.g., chat-only mode or read-only environment), print the exact pending state record in chat and explicitly state that it was not saved to disk.
