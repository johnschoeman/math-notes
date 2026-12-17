---
name: review-proof
description: Review a proof in a file in this repo for correctness and rigor, as a course grader would, with feedback aimed at learning. Use when the user asks to review, check or grade a proof, or names a thm*.txt file.
argument-hint: <file>
---

# Review Proof

Review the proof in `$ARGUMENTS`. When no file is given, list `thm*.txt` files in the repo root and ask which one.

## Workflow

1. Read the file. Identify the theorem statement, the stated proof idea (if any) and the proof.
2. Check the statement is written precisely, with quantifiers and domains.
3. Walk the proof line by line. Apply the Proof Review rules in `CLAUDE.md`.
4. Print the review in the format below.

## Checks

- Negation of quantified statements is correct.
- Each claim follows from the line before, a definition, or a cited theorem.
- Each cited theorem has its hypotheses verified (e.g. compactness before Bolzano–Weierstrass, limit stays in the set).
- Constants chosen before the variables they must not depend on (ε, δ, N order).
- No circular reasoning. The conclusion is not assumed.
- All cases are covered. Edge cases (empty set, `a = b`, endpoints) are handled or dismissed.
- Limits, subsequences and inequalities are justified, not just asserted.
- Proof idea matches the proof, when both are present.

## Output

Open with one or two sentences: the verdict (Correct, Correct with gaps, Incorrect) and what is right about the approach. Then number the issues, most serious first.

```
[Verdict and what is right, 1-2 sentences.]

## 1. The Major Flaw: [short title]

- **What you wrote:** [quote the line]
- **Why this fails:** [explanation, with a concrete counterexample when one exists]
- **Hint:** [pointer or guiding question]

## 2. [Next issue title]

- **What you wrote:** ...
- **Why this matters:** ...
- **Hint:** ...

**Small notes:** [typos, notation, style, one line]

**Concept to review:** [theorem, definition or pitfall]
```

Use "The Major Flaw" for the one issue that breaks the proof. Use `Why this matters` for gaps that do not break it. Write math with symbols (δ, ε, ∀, ∃). Omit empty parts. A correct proof gets the opening sentences only.

## Rules

- Math issues numbered first. Small notes last.
- Cite line numbers.
- Give hints, not fixes. Give the corrected step only when the user asks.
- Never edit the user's proof file.
- Never flag notation or typos unless they cause ambiguity.
- Praise a strong step in one phrase when it shows understanding.
