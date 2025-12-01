---
id: 04 flipped interaction planning
aliases: []
tags: []
---

## Flipped interaction pattern (AI asks you questions to plan)

### What the pattern is

- Instead of you giving all instructions up front, you:
  - State the task clearly.
  - Tell the AI to **ask you questions until it has enough info to build a plan**.

- The AI:
  - Reads your document / data.
  - Summarizes it (optional but common).
  - Asks clarifying questions to shape a better plan.
  - Then builds the step-by-step plan based on your answers.

---

### Why this is useful

- Avoids the AI making hidden assumptions (wrong audience, wrong tone, wrong length, etc.).
- Forces the AI to think: “What do I need to know to do this well?”
- You get:
  - A plan that fits your real goals.
  - Less backtracking later (“this isn’t what I wanted”).

- Especially helpful for:
  - Writing tasks (blog posts, summaries, explainers).
  - Any open-ended content where **audience**, **tone**, **length**, and **focus** matter.

---

### Core prompt pattern

Basic structure you used:

```text
Task: I would like to write a blog post based on this paper.

Read the document and ask me questions until you have enough information
to build a step-by-step plan to accomplish this task.
```

Key elements:

- State the **task** (“write a blog post based on this paper”).
- Tell it to:
  - “read the document”
  - “ask me questions”
  - “until you have enough information”
  - “to build a step-by-step plan”

This flips the interaction: instead of you guessing what it needs, it asks.

---

### Typical questions the AI will ask

Common categories it will probe:

- Audience
  - “Who is the target audience for the blog post?”

- Main message / takeaway
  - “What is the main takeaway you want readers to have?”

- Focus / scope
  - “Which sections or ideas from the paper should we emphasize?”

- Style / tone
  - “How formal or informal should the blog post be?”

- Length / format
  - “How long should the post be?”

These questions help it define constraints and priorities before planning.

---

### Handling too many questions at once

Problem: AI dumps a long list of questions in one go → overwhelming.

Fix:

- Tell it:

  ```text
  Ask me the questions one by one.
  ```

- Then it:
  - Asks Q1 → you answer.
  - Asks Q2 → you answer.
  - And so on, step-by-step.

Benefit:

- Easier to answer carefully.
- Conversation feels like an interview rather than a giant form.

---

### “You choose” pattern

When you don’t care about a detail, or the AI knows better:

- Example question:
  - “What specific sections of the paper would you like to focus on?”

- Instead of manually choosing:
  - Reply with something like:
    - “You choose the sections that best support the main takeaway (X).”

Effect:

- You push the decision back to the model, but with criteria:
  - “You choose, but optimize for this goal.”

This keeps things moving without you micromanaging every choice.

---

### How the flow typically looks

1. You upload / reference a document (e.g. academic article).
2. You give the task and the flipped-pattern prompt:
   - “Read it and ask me questions until you can build a plan.”

3. AI:
   - Summarizes the doc.
   - Asks an initial batch of questions.

4. You:
   - Optionally say “Ask one by one.”
   - Answer each question (audience, takeaway, length, etc.).
   - Use “you choose” where you don’t care about the specifics.

5. AI:
   - Builds a step-by-step plan for the task (e.g. blog structure).

6. You:
   - Review the plan.
   - Adjust if needed.
   - Then tell it to execute the plan step-by-step.

---

### When to use the flipped interaction pattern

Good cases:

- You know the **goal**, but:
  - aren’t sure what details matter most, or
  - don’t want to specify every parameter manually.

- You want the AI to:
  - surface missing requirements early.
  - adapt the plan to your audience and goals.

- You want to reduce:
  - rework (“this is the wrong angle”)
  - misaligned tone or level

Bad / less useful cases:

- Highly constrained, technical tasks where you already know every step precisely.
- Situations where you can’t answer questions (no time / information).

---

### Reusable flipped-pattern template

You can reuse this template for lots of tasks:

```text
Task: [clear description of what you want, e.g.
"Write a blog post based on the attached paper."]

Read the document(s), then ask me questions one by one
until you have enough information to build a detailed,
step-by-step plan to accomplish this task.

Focus your questions on:
- target audience
- main takeaway(s)
- scope / sections to emphasize
- length and format
- tone and style

Once you have enough, present the step-by-step plan.
```

Drop this at the start of a project, and you’ll usually get a much better plan with fewer painful surprises later.
