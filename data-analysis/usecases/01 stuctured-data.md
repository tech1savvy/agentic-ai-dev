---
id: 08 usecases
aliases: []
tags: []
---

## Handling output limits: continue / proceed pattern

> respond with: “Continue” or “Proceed”

## Recommended workflow for your own small documents

> Start with:
> “Extract this document into plain text and read the document.”

---

# Structured data like CSV files, XLSX

## Summary: How Code Interpreter handles structured data

### Why structured data is powerful

- Structured data (CSV, XLSX, well-formatted tables) is the easiest and most reliable type of input for Code Interpreter.
- Code Interpreter can:
  - load data
  - inspect it
  - clean it
  - transform it
  - analyze it
  - visualize it

- This is why data science workflows are being transformed — the friction from setup, tooling, and debugging is gone.

---

## Core interaction patterns

### 1. **Start with:**

**“Please read and explain the structure of the data.”**

This serves two purposes:

- Ensures Code Interpreter and you are looking at the same dataset.
- Verifies that it parsed the columns correctly.

This step acts as a **sanity check** before doing any analysis.

---

### 2. **Pull out a small slice to test alignment**

Ask it to:

- extract specific rows
- show particular columns
- produce a small table

This ensures:

- the right columns exist
- naming matches your expectation
- values are interpreted correctly

---

### 3. **Visualize with constraints**

Use explicit constraints when graphing, such as:

- which series
- how time should flow
- preferred structure
- scaling or ordering
- axis orientation

Code Interpreter will “fill in the rest,” so clarity in constraints prevents surprises.

If the visualization is slightly wrong:

- refine it conversationally
- tell it exactly what to adjust
  (“Flip the x-axis so years increase to the right.”)

Iteration is a key pattern.

---

### 4. **Transform the data step-by-step**

Instead of asking for a complex calculation and visualization in one jump:

- create an intermediate table
- examine it
- confirm correctness
- then visualize it

Example pattern:

1. Create new metric (ratio, difference, total, etc.)
2. Display the generated table
3. Visualize that table

This reduces hidden errors and clarifies intent.

---

### 5. **Investigate correlations or relationships**

You can ask:

- “What else in this dataset correlates with X?”
- “Check the correlation between A and B.”
- “Visualize A and B together.”

BUT:
GPT may miss relevant variables, so _you_ still think critically.
You can nudge it:

- “What about grants and contracts?”

It will:

- locate the right column (even if the name differs)
- handle data cleaning (removing `$`, commas, etc.)
- compute correlation
- confirm before continuing

---

### 6. **Expect pauses — use “continue” or “proceed”**

You’ll see this frequently because of:

- output length limits
- internal confirmation steps
- ambiguity in column identification

This is normal.
Just tell it to **continue**, **proceed**, or **yes** when it asks.

---

## Why this matters

Using Code Interpreter with structured data gives you a workflow where:

- data loading
- parsing
- cleaning
- numeric analysis
- statistics
- visualizations
- transformation

all happen conversationally, with no setup, no notebooks, no debugging, and no environment configuration.

It becomes a **co-pilot for exploratory data analysis**, dramatically speeding up:

- validation
- insight generation
- reporting
- research
- teaching
- learning

This is why it feels “revolutionary” to data science workflows.
