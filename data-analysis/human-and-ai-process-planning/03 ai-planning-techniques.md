---
id: 03 ai planning techniques
aliases: []
tags: []
---

## Techniques for AI Planning with Code Interpreter

### Overall goal

When using AI planning for bigger tasks (like turning a transcript into a 10–15 paragraph blog post + social posts), you want to:

- Break the work into **steps and substeps**.
- Let Code Interpreter **plan and execute**, but you remain the **conductor**.
- Save intermediate outputs so nothing is lost and you can debug when things go wrong.

---

## 1. Use AI planning for large outputs

- Long outputs (10–15 paragraphs, 30+ paragraphs, etc.) are hard to get in a single response.
- Instead:
  - ask Code Interpreter to **create a step-by-step plan**
  - execute each step one at a time
  - **reassemble** everything at the end into a single file

- Pattern:
  - AI plan → step-by-step execution → combine final pieces

---

## 2. Create separate plans for separate goals

- If you have multiple goals (e.g., blog post + social media posts):
  - ask for **separate plans**:
    - “Create a plan for the blog post.”
    - “Create a plan for the social posts.”

- Benefits:
  - each plan is focused
  - you can execute, refine, save, and reuse them **independently**
  - you avoid losing or forgetting one plan while working on the other

---

## 3. Refine the plan using the actual content

- Initial plans are usually **generic**.
- To make them better:
  - upload or reference the actual transcript/content
  - ask:
    - “Refine your blog post plan based on this transcript.”

- Result:
  - plan becomes **content-aware**:
    - specific intro topic
    - specific paragraphs (e.g., explain ChatGPT, explain Code Interpreter, compare them, give examples, recap)

- This often turns a high-level plan into:
  - a concrete paragraph-by-paragraph outline
  - directly actionable steps for writing

### Important caveat

- Don’t just skim:
  - make sure you tell it to read the **entire transcript**, not just the first 500 characters.

- More context → better, more accurate plan.

---

## 4. Edit the AI’s plan before execution

- You can and should **edit the plan**:
  - remove steps you don’t care about
  - adjust ordering
  - add constraints

- Example:
  - tell it: “Remove step 8.”
  - it regenerates the plan without that step.

- Principle:
  - don’t keep unnecessary steps in the plan
  - simplify before you run it

---

## 5. Save the plan as a file

- Once you have a solid plan:
  - tell Code Interpreter to **save the plan to a text file**.

- Why this helps:
  - you can reuse the plan later for:
    - other transcripts
    - other projects with similar structure

  - you have a stable reference even if the chat gets messy
  - in a new session, you can:
    - upload the plan
    - upload new content
    - say: “Refine this plan based on this new content.”

---

## 6. Execute the plan step by step

- Instruct Code Interpreter explicitly:
  - “Execute the plan step by step.”

- Key additions:
  - “Save the result of each step in a separate file.”
  - “At the start of each step, read the result of the last step and reflect to make sure this step aligns with it.”

### Why this is powerful

- Step-by-step execution:
  - respects the structure of the plan
  - lets you inspect each stage

- Saving each step to a separate file:
  - lets you download individual pieces
  - acts as a **safety net** if something breaks
  - allows you to see **exactly where** the process went off the rails

- Reflection at each step:
  - encourages coherence between paragraphs/sections
  - lets Code Interpreter adapt if the previous step did something unexpected

---

## 7. Handling model limits and “stopping early”

- Long plans with many paragraphs often hit:
  - **output length limits**
  - partial execution (e.g., only first 2–3 paragraphs edited)

- Your job as the human “conductor”:
  - notice when it **stops mid-plan**
  - coax it to continue using explicit prompts

### Useful prompts

- “Please proceed executing the plan for each topic sentence.”
- “Continue with the next paragraphs following the same pattern.”
- “You have only edited the introduction and first two paragraphs. Now edit the remaining paragraphs as well.”

### Strategy for large texts

- Treat it like:
  - “write a paper one paragraph at a time”
  - each paragraph saved as its **own file**

- At the end:
  - tell it to combine all the paragraph files into a single final document.

---

## 8. Debugging and keeping coherence

- When things go wrong:
  - open the individual step files
  - see where it misunderstood the task

- This lets you:
  - adjust prompts for later steps
  - refine or rebuild part of the plan
  - stop it doing useless work in later steps

---

## 9. Stitching everything together at the end

- After all steps are run and saved:
  - ask:
    - “Combine the 12 paragraphs and conclusion into a single file.”

- Optional:
  - “Zip all the individual files so I can download them.”

- This gives you:
  - one full blog post file for editing
  - plus optional access to all intermediate pieces if you want to tweak specific parts.

---

## 10. Summary: AI planning techniques checklist

When using AI planning with Code Interpreter, especially for big writing tasks:

- [ ] Ask for **separate plans** per goal (blog, social, etc.).
- [ ] Refine the plan using the **actual content**, not just generic descriptions.
- [ ] Edit the plan (remove steps you don’t need).
- [ ] **Save** the refined plan as a file for reuse.
- [ ] Execute the plan **step by step**, not all at once.
- [ ] Save the **output of each step** in separate files.
- [ ] At each step, **read and reflect** on the previous step’s output.
- [ ] Watch for early stopping and explicitly tell it to **proceed**.
- [ ] At the end, **combine** all the pieces into one file (or zip).

Used together, these techniques let you reliably build large, complex outputs with Code Interpreter, while staying in control of quality and structure.
