---
id: 01 good fits
aliases: []
tags: []
---

## Choosing Good Problems for Code Interpreter

### Why Problem Selection Matters

- Not every task is a good fit for Code Interpreter.
- There will always be some probability of error.
- A human remains responsible for:
  - checking outputs
  - deciding whether results are safe and usable
  - refining or rejecting answers

Code Interpreter is best used where:

1. It’s easy (or cheap) to check correctness.
2. Partial answers are still useful.
3. The tool _supports_ your thinking instead of replacing it.

---

## Guideline 1: Easy to Check, Hard to Solve

Pick problems where:

- It is **much easier to verify a solution** than to find it.
- Checking correctness is fast and inexpensive compared to generating the answer.

### Example: Wordle solver

- Constraint pattern:
  - 5-letter word
  - `e` is the 2nd letter
  - `t` is the last letter
  - must not contain letters like `r, y, u, i, …`

- Verifying a candidate (e.g., “beget”):
  - check positions → matches pattern
  - check forbidden letters → none present
    → easy, mechanical check.

- But _finding_ “beget”:
  - search many words in a dictionary
  - filter according to constraints
    → much harder than checking.

### Good problem types

- Constraint-satisfaction (puzzles, pattern-matching).
- Tasks where you have a clear rule to test candidate outputs.
- Situations where:
  - “Is this correct?” is quick
  - “Find a correct answer” is slow or tedious

### Alternative: Low-impact errors

- If correctness is hard to check, it can still be okay when:
  - mistakes are inexpensive
  - errors don’t cause serious harm
  - you can tolerate noise in the output

---

## Guideline 2: Partial Solutions Are Still Valuable

Choose tasks where:

- A **partial result is better than nothing**.
- You can **iterate** on the output and improve it over time.
- You still gain value even if the system is not perfect.

### Example: Organizing messy PDFs

- Start: a zip full of unorganized PDFs.
- Ask Code Interpreter:
  - “Propose a folder structure and categorize the files.”

- Result:
  - some documents get meaningful categories
  - an “Others” bucket holds unclear cases

- Even if:
  - categories are not perfect
  - some files are misclassified
    → you’re still better off than total chaos.

### Properties of good “partial” problems

- You can refine and correct results in later rounds.
- You don’t need 100% accuracy to benefit.
- Each iteration saves human time and reduces confusion.

---

## Guideline 3: Support Human Reasoning, Don’t Replace It

Pick problems where the tool:

- **Enhances your thinking** instead of doing it _for_ you.
- Gives you:
  - new perspectives
  - better structure
  - clearer visualizations
  - candidate ideas to evaluate

- Does **not** encourage intellectual laziness or cheating.

### Bad use case

- Cheating on exams or assignments:
  - trains you to avoid thinking
  - weakens creativity and problem-solving skills
  - undermines learning and expertise

### Good use case: Analyzing workshop registrations

- Free-text responses describing how people use AI tools.
- Ask Code Interpreter to:
  - group use cases into categories
  - provide alternative groupings (e.g., by engagement level, task complexity)

- Purpose:
  - understand your audience better
  - design better content and messaging
  - spark new ways of segmenting users

- The AI:
  - doesn’t decide for you
  - provides input that helps you reason.

### Another good use case: Brainstorming questions

- Generate possible audience questions about your presentation.
- Use them to:
  - stress-test your content
  - identify gaps
  - prepare better explanations

- AI output is raw material; **you** do the real thinking.

---

## Summary Checklist for Problem Selection

Before you use Code Interpreter, ask:

- **1. Is it easy to check the answer?**
  - Can I verify correctness faster than I can generate the solution myself?
  - Or, if not, are small mistakes acceptable?

- **2. Is a partial solution still helpful?**
  - Will a rough or incomplete answer move me forward?
  - Can I iteratively refine and correct the result?

- **3. Does this make me think more, not less?**
  - Am I using this to free time and mental energy for deeper thinking?
  - Or am I using it to avoid learning, understanding, or reasoning?
