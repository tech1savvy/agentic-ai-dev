---
id: best-practices
aliases: []
tags: []
importance: 1
---

## Saving Intermediate Files

### Why

To avoid losing progress, support branching the project in multiple directions, and allow safe assembly of different outputs.

### How

- Save files at every major stage of the workflow.
- Maintain multiple versions so you can revert or branch easily.
- If an Advanced Data Analysis session times out, re-upload the saved intermediate files.
- Request zip archives to bundle all generated outputs.
- Reuse intermediate outputs across separate conversations by uploading them as fresh starting points.

---

## Always Plan Step-by-Step

### Why

A detailed plan ensures smooth progress, reduces mistakes, and improves repeatability.

### How

- Collaborate with Advanced Data Analysis to create granular, actionable plans.
- Save these plans as files for reuse.
- Upload the saved plan to restart or continue the process in new sessions.

---

## Use Mementos

### Why

To maintain clarity about what has been done and what remains, even across multiple sessions.

### How

- Create small files summarizing:
  - the full plan
  - the current step
  - what is completed or pending

- Upload these mementos to resume work from an exact point.
- Keep them separate from the main plan.

---

## Always Have Advanced Data Analysis Read and Explain Documents/Data

### Why

To ensure both you and the model share the same understanding before acting on the content.

### How

- Ask it to explain documents in multiple ways.
- Have it generate examples, rephrasings, or concept demonstrations to validate understanding.
- Use these explanations to confirm alignment before moving ahead.

---

## Use Error Detection Methods

### Why

To catch inconsistencies early and maintain accuracy throughout the workflow.

### How

- Refer to specific identifiers, quotes, or data points during analysis.
- Build test cases (real or synthetic) to check whether outputs match expectations.
- When real data isn’t available, simulate realistic data to test the logic.

---

## Ask Advanced Data Analysis to Try Alternate Approaches

### Why

If a method fails or stalls, switching strategies prevents dead ends and supports continuous progress.

### How

- Ask for alternative strategies or variations.
- Request reasoning behind each alternative.
- Use the strategy list to choose the most promising next step.

---

## Think of Prompts as Constraints

### Why

Clear constraints guide the model toward outputs that match your exact intention.

### How

- State goals, requirements, guardrails, formats, and exclusions explicitly.
- Avoid vague phrasing; specify characteristics you actually want.
- Treat the prompt like a spec that the model must satisfy.

---

## Edit the Conversation When Errors Occur

### Why

Editing prevents incorrect assumptions or flawed content from contaminating later steps.

### How

- Whenever a wrong answer appears, edit the message that caused it.
- Regenerate the answer to keep the conversation clean.
- Remove incorrect statements before moving forward.

---

## Get Key Information into the Conversation

### Why

The model reasons best when all relevant material is visible in the chat history.

### How

- Paste key facts, rules, data samples, or instructions directly into the conversation.
- Keep relevant information recent so the model can reference it easily.
- Ensure you and the model see the same context.

---

## Tell Advanced Data Analysis to Analyze Without Python When Needed

### Why

Some tasks require reasoning over text, not code execution.

### How

- Specify “analyze manually” or “do not use Python” for textual tasks.
- Reserve Python for structured data, math, files, and computation.
- Use manual analysis for reading, summarizing, interpreting, or reasoning on prose.
