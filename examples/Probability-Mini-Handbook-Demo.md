# Mathematical Statistics (Demo) Exam Prep Handbook

> **Note:** This is a **sanitized, synthetic mini-demo** illustrating how `exam-prep-tutor` structures scope evidence, homework errata audits, zero-prerequisite prose, embedded SVG visuals, spoiler-free quizzes, stateful grading, anti-masking variations, and a 1-page pre-exam cheat sheet.

> **Resume Position:** [C1 Foundations](#study-c1) `[x]` complete; currently working on **[C2 Maximum Likelihood Estimation](#study-c2)** (`2 / 3` graded). Next task: submit pending anti-masking variation **`C2-V2`** and ungraded item **`C2-Q3`**.
>
> **Authoring Progress:** Scope audit, Roadmap, C2 complete demo chapter, Appendix grading log, and One-Page Cheat Sheet generated.
>
> **How to Use:** Read chapters in roadmap order and submit partial quiz batches anytime (e.g., `C2-Q1 ..., C2-Q2 ... (unsure)`). Show intermediate steps.

---

## 1. Exam Scope & Evidence

**This Sitting:** Closed-book, 120 minutes, 100 marks (Source: *Course Syllabus v2.1, p. 1*: Part I Short Answer 30 marks + Part II Derivations & Estimation 70 marks). Standard normal and $t$-tables provided on the exam sheet.

**Course Conventions:** Sample variance $S^2 = \frac{1}{n-1}\sum (X_i - \bar{X})^2$ denotes the **unbiased** estimator; MLE variance uses $B_2 = \frac{1}{n}\sum (X_i - \bar{X})^2$. Always explicitly write the indicator constraint when the distribution's support depends on the unknown parameter $\theta$.

| Topic | Current Status & Source | Papers Seen / Complete Papers | Past Question IDs & Marks | Learning Objective & Chapter |
| :--- | :--- | :---: | :--- | :--- |
| Sample moments & unbiased variance $S^2$ | **Required** (Syllabus §1.2; Homework Set 1) | 3 / 3 | Sample Papers A/B/C Q1 (10 marks) | Compute $\bar{X}, S^2$ and distinguish $S^2$ vs. $B_2$, [C1](#study-c1) |
| Maximum Likelihood Estimation (interior & boundary cases) | **Required** (Syllabus §2.3; Homework Set 3) | 3 / 3 | Sample Papers A/B/C Q4 (15 marks) | Derive MLEs for both smooth interior and parameter-dependent boundary supports, [C2](#study-c2) |
| Bayesian conjugate priors | **Excluded** (Instructor announcement Week 10: explicitly omitted this term) | 0 / 3 | — | Skip cleanly |
| Method of Moments for truncated families | **Unconfirmed** (Not observed in sample; syllabus phrasing ambiguous) | 0 / 3 | — | Keep flagged as low-priority until instructor clarifies |

**Gaps, Conflicts & Verified Errata:**
- **Independent Homework Key Audit — 1 Error Caught (Do NOT memorize blindly!):** In *Homework Set 3, Problem 4* (Uniform $U(0, \theta)$), the printed solution sheet mistakenly took $\frac{d}{d\theta}\ln(\theta^{-n}) = -\frac{n}{\theta} = 0$ before asserting "no MLE exists." That is **mathematically wrong**: the indicator constraint $0 < x_i \le \theta$ restricts the nonzero domain to $\theta \ge \max(x_i)$, where $L(\theta) = \theta^{-n}$ is strictly decreasing, giving the exact boundary maximum $\hat{\theta}_{\text{ML}} = \max(X_i)$.

---

## 2. Learning Roadmap & Mastery Progress

```mermaid
flowchart LR
    C1["C1: Sample Statistics & Bias"] --> C2["C2: Maximum Likelihood (Interior vs Boundary)"]
    C2 --> C3["C3: Confidence Intervals & Testing"]
```

| Status | Chapter & Quiz | Prerequisites & Core Objective | Graded / Total | First Attempt / Graded Marks | Retest / Review |
| :---: | :--- | :--- | :---: | :---: | :--- |
| [x] | [C1 Sample Statistics](#study-c1) · *(summary)* | Prereq: None; Goal: Compute $\bar{X}, S^2$ and prove unbiasedness | 3 / 3 | 18 / 20 (90%) | Cleared |
| [ ] | [C2 Maximum Likelihood](#study-c2) · [Quiz](#study-c2-quiz) | Prereq: C1; Goal: Solve interior & boundary MLEs without blind differentiation | 2 / 3 | 6 / 12 (50%) | `C2-V2` pending |
| [ ] | C3 Intervals & Testing *(planned)* | Prereq: C1–C2; Goal: Construct pivotal CIs and two-sided tests | 0 / 4 | Pending | — |

---

<a id="study-c1"></a>
*(C1 omitted in this mini-demo; C2 below demonstrates full zero-prerequisite authoring standards.)*

---

<a id="study-c2"></a>
# Chapter 2 (C2): Maximum Likelihood Estimation (Interior vs. Boundary)

> **Chapter Role:** Chapter 1 estimated parameters by matching sample averages to population moments, which fails to tell us which parameter value makes the *actual observed data* most plausible. Maximum Likelihood Estimation (MLE) solves that directly—and accounts for 15% of the final exam.

## 2.1 Concrete Problem & Disambiguating Overloaded Notation

Suppose you observe four independent measurements $x_1 = 1.2, x_2 = 2.5, x_3 = 0.8, x_4 = 3.1$ from a probability model with an unknown parameter $\theta$. Which value of $\theta$ makes observing this exact sample most probable?

- **Likelihood Function $L(\theta)$ (first use):** The joint probability density (or mass) of the observed sample, **viewed as a function of the unknown parameter $\theta$** with the data $x_1, \dots, x_n$ held fixed:
  $$L(\theta) = \prod_{i=1}^{n} f(x_i; \theta)$$

> **Overloaded Notation Disambiguation — Joint PDF $f(x_1,\dots,x_n; \theta)$ vs. Likelihood $L(\theta)$:**
> Both use the exact same algebraic expression, which constantly trips beginners up:
>
> | Expression | Variable (changes) | Fixed | Integrates to 1? |
> | :--- | :--- | :--- | :---: |
> | **Joint PDF** $f(\mathbf{x}; \theta)$ | Data $\mathbf{x}$ | Parameter $\theta$ | **Yes** (over $\mathbf{x}$) |
> | **Likelihood** $L(\theta)$ | Parameter $\theta$ | Observed data $\mathbf{x}$ | **No** (not a PDF in $\theta$!) |

## 2.2 Mechanism, First-Principles Derivation & The Two Regimes

Why do we usually maximize $\ell(\theta) = \ln L(\theta)$ instead of $L(\theta)$ directly? Because $\ln(\cdot)$ is **strictly increasing**, so $\ln L(\theta)$ achieves its maximum at the exact same $\theta$, while turning messy products $\prod$ into easy sums $\sum$.

However, **taking a derivative $\ell'(\theta) = 0$ only finds smooth interior peaks**! Whenever the distribution's nonzero range (its **support**, i.e., the set of $x$ where $f(x;\theta) > 0$) depends on $\theta$, $L(\theta)$ hits a **vertical cliff** where $L(\theta)$ jumps to $0$, and its maximum sits right on the boundary edge:

![MLE Interior Stationary Point vs Boundary Extrema](./assets/probability-demo/mle-interior-vs-boundary.svg)

### Formula Classification (No Rote Memorization)
- **Fundamental Law (understand & keep):** $\hat{\theta}_{\text{ML}} = \arg\max_{\theta \in \Theta} \prod_{i=1}^{n} f(x_i; \theta)$ — always keep the support constraint attached!
- **Derived Result (re-derivable in 3 lines):** For $X_i \sim U(0,\theta)$,
  1. Write the full piecewise likelihood: $L(\theta) = \theta^{-n} \cdot \mathbf{1}\!\left(\max_i x_i \le \theta\right)$ (since every $x_i$ must satisfy $0 < x_i \le \theta$).
  2. Notice that for $\theta < \max_i x_i$, at least one observation is impossible, so $L(\theta) \equiv 0$.
  3. On the valid domain $\theta \ge \max_i x_i$, $\theta^{-n}$ decreases strictly as $\theta$ grows, so the highest point is the smallest valid $\theta$: $\hat{\theta}_{\text{ML}} = \max(X_i)$.
- **2-Second Sanity Check:** Substitute your data $x = \{1.2, 2.5, 0.8, 3.1\}$. Any valid estimate for the upper bound $\theta$ of $U(0,\theta)$ **must** satisfy $\hat{\theta} \ge 3.1$; an estimate like $2.5$ makes $x_4 = 3.1$ impossible ($L(2.5) = 0$).

## 2.3 Exam-Ready 4-Step Checklist

1. **Check support first:** Does the range of $x$ contain $\theta$?
   - **No** -> Go to Case A (take $\ln$, set $\ell'(\theta) = 0$, verify maximum).
   - **Yes** -> Go to Case B (write the exact inequality on $\theta$ using $\max x_i$ or $\min x_i$).
2. **Determine monotonicity on the valid domain:** Check whether $L(\theta)$ strictly increases or strictly decreases with $\theta$.
3. **Lock the boundary endpoint:** Decreasing -> left boundary ($\max X_i$); increasing -> right boundary ($\min X_i$).
4. **Run the 2-second domain check:** Confirm your estimator never violates the data bounds.

## 2.4 Common Trap: Right vs. Wrong Contrast

- **WRONG (blind calculus):** Differentiating $\ln(\theta^{-n}) = -n\ln\theta \implies -n/\theta = 0 \implies$ "no solution / $\theta \to \infty$." *Why it fails:* it ignores the hard cliff at $\theta = \max(x_i)$ and forgets that a monotone function on $[\max x_i, \infty)$ peaks at its endpoint, where the derivative is nonzero.
- **RIGHT (domain-first reasoning):** State $\theta \ge \max(x_i)$, observe $\frac{d}{d\theta}(\theta^{-n}) = -n\theta^{-n-1} < 0$ everywhere on the valid domain, and conclude $\hat{\theta}_{\text{ML}} = \max(X_i)$.

<a id="study-c2-quiz"></a>
## 2.5 Chapter 2 (C2) Mastery Quiz (3 items, 20 marks)

> Submit partial batches anytime using stable IDs (e.g., `C2-Q1 ..., C2-Q2 ... (unsure)`). Show intermediate steps.

1. **C2-Q1** (Short Derivation, 6 marks, Original practice) Let $X_1, \dots, X_n \stackrel{\text{i.i.d.}}{\sim} \text{Exp}(\lambda)$ with PDF $f(x;\lambda) = \lambda e^{-\lambda x}$ for $x > 0$ ($\lambda > 0$). Derive the MLE $\hat{\lambda}_{\text{ML}}$ and verify it is a maximum.
2. **C2-Q2** (Derivation, 6 marks, Adapted from Syllabus §2.3) Let $X_1, \dots, X_n$ be i.i.d. with shifted exponential PDF $f(x;\theta) = e^{-(x-\theta)}$ for $x \ge \theta$, and $0$ otherwise. Find the MLE $\hat{\theta}_{\text{ML}}$ with full justification.
3. **C2-Q3** (Two-Parameter Boundary, 8 marks, Original practice) Let $X_1, \dots, X_n \stackrel{\text{i.i.d.}}{\sim} U(\theta_1, \theta_2)$ with $\theta_1 < \theta_2$. Derive the joint MLE $(\hat{\theta}_1, \hat{\theta}_2)$ and verify your result on the sample $\{2.1, 4.8, 3.0, 6.2\}$.

---

## Appendix: Personal Mistake & Mastery Log

### C2 Attempts & Independent Verification

| Item ID | First Attempt / Max | Error Cause, Uncertainty & Prevention Cue | Retries & Independent Verification | Next Review |
| :--- | :---: | :--- | :--- | :--- |
| C2-Q1 | 6 / 6 | Mastered (correctly checked $\ell''(\hat{\lambda}) = -n/\hat{\lambda}^2 < 0$). | Cleared on first attempt | After C3 |
| C2-Q2 | 0 / 6 | **Boundary trap:** Set $\frac{d}{d\theta}\ell(\theta) = n = 0$ and stopped. Forgot that $x_i \ge \theta\ \forall i \iff \theta \le \min(x_i)$, and $L(\theta) = e^{n\theta - \sum x_i}$ is strictly *increasing* in $\theta$, peaking at the right edge $\min(X_i)$. **2s check:** $\hat{\theta}$ cannot exceed the smallest observation! | **Pending (`C2-V2`)** — fresh anti-masking variation below | Pending clearance |
| C2-Q3 | Pending | Not yet submitted. | — | — |

**Pending Verification Variations:**
- **`C2-V2` (linked to `C2-Q2`, 6 marks — anti-masking paired contrast):**
  Consider two distributions observed on the *same* sample $\{3, 5, 8\}$:
  (a) $f_1(x;\theta) = \frac{2x}{\theta^2}$ for $0 < x \le \theta$;
  (b) $f_2(x;\theta) = 2e^{-2(x-\theta)}$ for $x \ge \theta$.
  For each model, state the valid nonzero domain of $\theta$, determine whether $L(\theta)$ increases or decreases on that domain, find $\hat{\theta}_{\text{ML}}$ symbolically and numerically, and show why swapping $\max$ and $\min$ fails the 2-second domain check. *(Show full steps; solution withheld until attempted.)*

### One-Page Pre-Exam Cheat Sheet (Last-12h / 10-Min Scan)

- **High-Frequency Formulas & Fragile Conventions:**
  - **MLE First Check:** Support depends on $\theta$? **No** -> $\ell'(\theta)=0$; **Yes** -> lock domain ($\theta \ge \max X_i$ or $\theta \le \min X_i$) + check monotonicity.
  - **Variance notation:** Unbiased $S^2$ divides by $n-1$; Normal MLE variance $B_2$ divides by $n$.
- **Personal Redline Checklist & 2-Second Sanity Checks:**
  - Never differentiate $L(\theta)$ blindly when the indicator bounds contain $\theta$ (`C2-Q2` redline!).
  - After computing any boundary MLE, test it against the concrete sample: $U(0,\theta)$ must satisfy $\hat{\theta} \ge \max x_i$; shifted $x \ge \theta$ must satisfy $\hat{\theta} \le \min x_i$.
