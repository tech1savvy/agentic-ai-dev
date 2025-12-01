---
id: 05 working with small documents
aliases: []
tags: []
---

## Gauging Task Difficulty in Code Interpreter

### Two Key Factors

Understanding task difficulty depends on two main questions:

1. **How structured is the data?**
2. **How large is the data, especially if it's unstructured?**

---

## Structured vs. Unstructured Data

### Structured Data

> Examples: CSV files, Excel tables, databases.

- Clear format with defined fields and rows.
- Code Interpreter handles these easily.
- Tasks such as visualization, aggregation, or transformation are straightforward.

### Unstructured Data

> Examples: PDFs, raw text blocks, reports, scattered information.

- Even if visually structured, underlying text may be messy or irregular.
- Harder for Code Interpreter to parse without human hints.
- Requires:
  - describing the structure
  - telling it what tables contain
  - clarifying headers, columns, or expected patterns

- Often involves iterative back-and-forth to rebuild structure.

### Example Comparison

- CSV extracted from Vanderbilt’s annual report → easy visualization.
- Same information pulled directly from the PDF → requires heavy guidance to reconstruct tables.

---

## Document Size and Its Impact

### Small Unstructured Documents

- If you can copy/paste the entire text into a single message without hitting limits, it’s “small.”
- These are easy for Code Interpreter to read, understand, and analyze in full context.

### Large Unstructured Documents

- Example: a 40-page financial report.
- Cannot be pasted into a single message.
- Code Interpreter cannot read the entire document at once.
- Requires:
  - splitting into smaller chunks
  - processing section-by-section
  - reassembling structure

- Makes tasks more complex and less direct.

---

## Why Size Matters

- Code Interpreter has a limit on how much text it can read at one time.
- Structured data can be larger because the model doesn't need to “understand” it in the same way.
- Unstructured data must often be read and interpreted, and large documents exceed the model’s reading window.

---

## Practical Guidelines for Beginners

- Start with **structured** datasets.
- Choose documents small enough to paste into a single message.
- Avoid large, messy PDFs until you’ve learned the advanced text-processing techniques.
