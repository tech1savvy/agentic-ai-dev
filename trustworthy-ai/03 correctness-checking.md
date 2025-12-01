---
id: correctness-checking
aliases: []
tags: []
---

## Why Easy Correctness-Checking Matters

If a task requires perfect or near-perfect accuracy, it must also be easy to verify whether the answer is correct. This ensures that:

- experimentation is safe
- errors are quickly caught
- real-world usage does not introduce hidden risks

When correctness is essential but verification is hard, generative AI becomes a poor fit.

## Example: Wordle

Wordle illustrates the importance of cheap verification.

### Given pattern

- five-letter word
- second letter: **e**
- last letter: **t**
- several letters eliminated
- word must be valid English

The model suggested **beset**.

### Checking correctness

- matches pattern: yes
- contains prohibited letter **s**: yes
- result: incorrect

Verification took seconds.

### Key insight

Even if the model fails to generate correct solutions consistently, the cost of checking each answer is low, making the problem safe to attempt with generative AI.

## Broader Principle

Tasks like word puzzles, crosswords, and constrained pattern-filling problems are well-suited for generative models because:

- rules are explicit
- answers can be validated quickly
- inconsistencies are immediately visible

---

## Choosing When to Use AI

---

Use generative AI when:

- correctness matters
- verification is cheap and unambiguous

Avoid using it when:

- correctness matters
- validation is difficult, expensive, or unclear

Cheap correctness-checking is the foundation for safe high-accuracy AI use.
