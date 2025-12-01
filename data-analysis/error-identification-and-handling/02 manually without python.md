---
id: 02 manually without python
aliases: []
tags: []
---

## Manual pattern – force GPT-4 to analyze text (not Python)

### Problem

- In Code Interpreter, sometimes the model:
  - Writes **Python code** to “analyze text” (e.g., tokenize, count word frequencies).
  - Uses libraries like **NLTK** or simple frequency counts.

- This **misses the real strength of GPT-4**:
  - We want **semantic understanding**, not crude stats.
  - Python text analysis gives low-level, often useless results (e.g., “going, document, travel, policy” as top words).

### Red flags to watch for

- It says things like:
  - “I can use simple text analysis to identify frequently occurring words or phrases.”
  - “I’ll use the Natural Language Toolkit (NLTK)…”
  - “I’ll use simple Python code to tokenize the transcript and identify frequent words.”

- Output looks like:
  - A list of common words, not real **themes** or **ideas**.
  - Errors related to Python/NLTK, not to understanding the text.

### Goal

- For **reasoning about text** (themes, structure, meaning, ambiguities, summaries, outlines):
  - We want **GPT-4 itself** to read and reason about the text.
  - Python should only be used (if at all) to **load / move / slice** text, not to interpret it.

---

## The manual pattern: how to tell it “use GPT-4, not Python”

### Core phrasing

Use prompts like:

- `Manually identify key points and themes in this transcript.`
- `Manually summarize this document.`
- `Manually outline the main sections and arguments.`
- `Do this without using Python.`
- Or combined:
  - `Manually identify key points and themes in this transcript without using Python.`
  - `Manually summarize and analyze the text without Python.`

**Intent:**
Tell it explicitly: _you_ (GPT-4) do the reasoning; don’t write analysis code.
