---
id: 06 getting information in conversation
aliases: []
tags: []
---

## Ensuring Code Interpreter Has Access to Knowledge

### Why This Matters

- Good reasoning, writing, filtering, or transformation depends on the model having **clear access to the relevant information**.
- If you can _see_ the needed information in the conversation, the model can use it effectively.
- When information is absent or partially visible, reasoning becomes weaker and hallucinations become more likely.

---

## Reading and Rereading Documents

### Visibility of Extracted Information

- When Code Interpreter reads a file using Python, extracted text often appears directly in the chat output.
- Anything visible in the conversation becomes part of the model’s accessible working memory.
- This improves accuracy for:
  - referencing
  - reasoning
  - summarizing
  - extracting
  - reformatting

### Why Rereading Helps

- Sometimes the initial extraction lacks certain details (e.g., identifiers, labels, codes).
- By asking it to “reread” or “extract additional information,” you force it to draw more structure into the conversation.
- Even if it doesn’t run Python again, it may already have the full text loaded from the first extraction.

---

## Two Ways Rereading Behaves

### 1. No Python Execution (Pure Language Model Output)

If no new Python code runs, it means one of two things:

- **The data is already present in the conversation**, so it can summarize or reorganize it directly.
- **It is relying on training data or hallucinating**, not retrieving from your actual file.

### 2. Python Execution (Actual Document Access)

- Indicates it is genuinely pulling new text or structure from the file.
- Clear sign that the model is reading from the uploaded source rather than its background knowledge.

---

## How to Know What It’s Using

- Presence of the gray Python output boxes → confirmed document access.
- Absence of Python calls → could be valid (if data is already in context) or could be hallucinated.
- Best reliability: ensure the relevant text is explicitly embedded in the conversation.

---

## Why Visibility in the Chat Window Matters

- If you want reasoning tasks to be correct, the model needs the information **in front of it**.
- When summaries, outlines, or extracted text appear directly in the dialogue:
  - you know what the model sees
  - you can verify accuracy
  - you reduce the reliance on training data
  - you reduce hallucination risk

---

## The 1040 Example

- First extraction used Python → full form text made available in conversation.
- Later “reread” steps did not use Python → reused text already in context.
- Because the form is common, the model _could_ draw from training data, but here it likely reused the extracted text.

---

## Practical Strategy for Reliable Reasoning

- When working with documents:
  - extract the content
  - display or summarize it in the conversation
  - ensure the key details you need are directly visible

- If struggling:
  - think: _How do I get this information into the conversation so I can see it?_
  - once visible, reasoning tasks become much more accurate and robust.

---

If you want, I can prep a combined “Reasoning Best Practices” section for your full notebook.
