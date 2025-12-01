---
id: 04 heuristic
aliases: []
tags: []
importance: 1
---

## Heuristic: When Are Hallucinations More Likely?

“==If output is much bigger than your input, the AI is more likely to hallucinate.”

### Core idea

- Compare:
  - **How much information you give** in the prompt
  - vs **How much information the model generates**

- If output ≫ input, the model must **fill in a lot of gaps** → higher risk of:
  - Fabrication
  - Wrong details
  - Overconfident answers

---

## Case 1: Small input → Large output (high hallucination risk)

### Example

- Prompt:

  > “Generate a sample receipt from a car rental company that includes all forms of insurance.”

- Characteristics:
  - Very short prompt
  - No concrete details (company name, prices, dates, taxes, locations, etc.)
  - Model must invent:
    - Company name
    - Charge structure
    - Policy names
    - Taxes, totals, formatting

### What’s happening

- The model is:
  - Using general patterns from training data
  - Generating **synthetic, plausible-looking content**

- This is:
  - Great if you _want_ fake / sample data
  - Risky if you need _true facts about the real world_

### Good use of “hallucination”

- Synthetic / fake data for:
  - Practice
  - Testing dashboards, pipelines, or notebooks
  - Prototyping workflows without using sensitive data

- Key point:
  - You **expect** it to make things up, and that’s _the goal_.
