---
id: 08 
aliases: []
tags: []
---

## Working with very large documents in Code Interpreter

### Core challenge

- Some documents (e.g. 100+ pages) are too large to paste into a single chat message.
- We still want the LLM (ChatGPT / GPT-4) to:
  - Read and understand the document.
  - Extract context.
  - Support analysis and reasoning.

- To make this possible, we must **break the document into smaller pieces** that:
  - Fit within message/token limits.
  - Can be processed incrementally in code interpreter.

---

## General strategy: break into units and process incrementally

- Take the big document and split it into **units** the model can handle:
  - Pages
  - Character chunks (e.g. 2,000 characters at a time)
  - Slides (for presentations)
  - Paragraphs/sections (if structure allows)

- For each unit:
  - Extract text.
  - Run summarization / analysis.
  - Optionally save results to files for later combination.

---

## Method 1: Split by page (PDF example)

### Scenario

- Example: Vanderbilt enrollment report, ~23 pages.
- Too large to paste as a single message.

### Steps

1. Upload the PDF to code interpreter.
2. Ask code interpreter to:
   - Extract **each page** as plain text.
   - Save each page as a **separate text file** (e.g. `page_01.txt`, `page_02.txt`, …).

3. For each page/file:
   - Open it.
   - Summarize or analyze that page.

### Why separate files matter

- Make it easier to:
  - Refer to specific parts of the document (e.g. “page 7”).
  - Write Python code that processes pages **one-by-one**.
  - Track which pages have already been processed.

- Code interpreter can:
  - Loop through files.
  - Maintain progress across iterations (which page index it’s on).

---

## Method 2: Split by character chunks (e.g. 2,000 characters)

### When to use this

- When page boundaries are not ideal.
- When you want a **smaller unit than a full page**:
  - For very dense text.
  - When you care about finer-grained summaries.

### Steps

1. Extract the full document text into a single large string.
2. Ask code interpreter to:
   - Process the text in chunks (e.g. 2,000 characters at a time).
   - For each chunk:
     - Summarize, outline, or extract key points.

3. Possible chunk sizes:
   - 2,000 characters (fine-grained).
   - 10,000–15,000 characters (coarser).

### Important tradeoff

- The **chunk size becomes your unit**:
  - If you summarize per 2,000 characters, your summary is at that granularity.
  - If you chunk by page, your summaries are page-level.

- To get more global structure:
  - First summarize each chunk.
  - Then feed those summaries back in and ask for a higher-level summary.

---

## Method 3: Split by slides (for presentations)

### Scenario

- Example: 120-slide PowerPoint deck.
- Goal: Extract key points from each slide.

### Steps

1. Upload the PowerPoint file.
2. Ask code interpreter to:
   - Iterate slide by slide.
   - Read content for each slide.
   - Summarize the key points per slide.

### Behaviour and limitations

- The model often:
  - Processes a limited number of slides at a time (e.g. 5–15 slides).
  - Then stops and asks: “Do you want me to proceed?”

- You may need multiple back-and-forth steps:
  - “Proceed with the next set of slides.”
  - Repeat until all slides are processed.

- This is **slower**, but:
  - Ensures that information from each slide gets into the conversation.
  - Builds a detailed per-slide understanding.

---

## Performance and iteration costs

- Breaking a large document down is powerful but **time-consuming**:
  - Each page/chunk/slide must be opened, read, and summarized.
  - Output length limits also constrain how much can be done in one go.

- Expect:
  - Multiple iterations (“Continue / proceed” cycles).
  - Some manual steering to finish the full document.

---

## Choosing your unit of work

- Possible units:
  - Page
  - Characters (e.g. 2,000–10,000)
  - Slide
  - Paragraph/section (if markup supports it)

- Consider:
  - Do you need **fine-grained** summaries (sub-page)?
    - Use characters/paragraphs.

  - Are pages already meaningful units (reports, forms)?
    - Use pages.

  - Is it a slide deck?
    - Use slides.

- Remember:
  - Your chosen unit is the **fundamental size** at which:
    - Summaries will be generated.
    - Outlines will be built.
    - Information enters the conversation.

---

## Tracking progress across many pieces

- Problems to solve:
  - “Where am I in this document?”
  - “Which pages/slides/chunks have already been processed?”

- Typical pattern:
  - Use file names (`page_01.txt`, `chunk_03.txt`, `slide_10`) and simple loops in Python.
  - Ask code interpreter to:
    - Print which file/slide it is working on.
    - Write intermediate results to new files (e.g. `summary_page_01.txt`).

---

## Do we really need the whole document?

- Important design question:
  - Do you truly need to read and summarize **every single page/slide**?

- Alternatives:
  - Skim only:
    - Table of contents.
    - Executive summary.
    - Relevant sections (if you know where to look).

  - Use document structure (headings, bookmarks) to jump to key parts.

- Because:
  - Full detailed processing of huge documents is possible, but slow and chat-heavy.
  - Sometimes a targeted approach is enough for the task.

---

## Practical workflow template for big documents

1. Decide the **unit of work**:
   - Page, chunk of characters, slide, or section.

2. Use code interpreter to:
   - Extract the document.
   - Split it into files/chunks based on that unit.

3. For each unit:
   - Summarize or extract the needed information.
   - Optionally store per-unit results in files.

4. After processing:
   - Feed the per-unit summaries back in batches.
   - Ask for a **higher-level summary, outline, or analysis**.

5. Re-evaluate:
   - Did you really need more granularity?
   - Do you need to read more pages/slides, or is the extracted context enough?

---

If you’d like, next step I can turn this into a reusable “prompt template” you can paste into ChatGPT whenever you upload a long PDF or slide deck, so it automatically follows this workflow.
