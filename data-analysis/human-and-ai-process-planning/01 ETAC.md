---
id: 01 ETAC
aliases: []
tags: []
---

## Extract → Transform → AI → Create (ETAC)

### Overview

When using Code Interpreter, the most useful mental model is:

**Extract → Transform → AI → Create**
(or **Extract → Transform → Analyze → Create**)

This separates the workflow into clear stages and highlights what Code Interpreter can do that plain ChatGPT cannot.

---

## What ChatGPT Already Does (the middle of the pipeline)

ChatGPT alone can:

- analyze text
- transform text
- generate new text
- reason over written content

But it cannot:

- extract information directly from files
- run Python
- manipulate images, video, audio, or Excel
- create actual files like PowerPoints, GIFs, or ZIPs

That’s where Code Interpreter’s outer layers—**Extract** and **Create**—matter.

---

## Stage 1: Extract

Extraction means pulling information or media out of uploaded files.
Code Interpreter can extract from many formats:

### What it can extract

- **Text** (PDFs, docs, text files)
- **Metadata** (authors, creation dates, titles, etc.)
- **Frames** from videos
- **Audio features** or segments
- **Table structures** from spreadsheets
- **Image elements** (faces, objects — using computer vision)
- **Pages** from documents
- **Structured data** (CSV, Excel columns, headers)

### Examples

- Extract column names from an Excel sheet.
- Pull individual pages from a PDF.
- Grab frames from a video.
- Identify objects or faces in an image.
- Extract timestamps or text segments from an audio file.

### Why extraction matters

- You no longer need to copy-paste content manually.
- Information becomes visible in the conversation for reasoning.
- You can automate operations across entire collections of files.

---

## Stage 2: Transform

Transformation is modifying the extracted data or media.

### Examples

- resize images
- convert videos into shorter clips
- clean datasets
- merge, split, or restructure tables
- isolate document sections
- convert PDFs into text or markdown
- crop or adjust colors in images

These are operations ChatGPT _alone_ cannot perform—Python enables them.

---

## Stage 3: AI (Analyze / Interpret / Infer)

This is the core language-model reasoning layer.

### AI tasks

- summarizing extracted text
- categorizing documents
- generating insights
- interpreting constraints (e.g., Wordle logic)
- proposing file structures
- brainstorming options
- answering questions about content

This is the same capability as ChatGPT, but now applied to:

- extracted data
- transformed media
- structured outputs
- content too large or complex to paste manually

---

## Stage 4: Create

Creation means producing new output files automatically.

### What it can create

- PowerPoint presentations
- GIFs
- CSVs
- ZIP archives
- formatted PDFs
- datasets
- edited images
- split audio clips
- video snippets

### Examples

- take video → extract frames → transform → create a GIF
- extract pages → create a ZIP of individual PDFs
- analyze data → create a PowerPoint summarizing trends
- read images → create a CSV catalog of file metadata
- process images → create a ZIP of stylized versions

### Why creation matters

- You’re no longer stuck copying text back into external tools.
- You can automate complete workflows end-to-end.

---

## Differentiating ChatGPT vs Code Interpreter

| Capability                    | ChatGPT | Code Interpreter |
| ----------------------------- | ------- | ---------------- |
| Analyze pasted text           | ✔️      | ✔️               |
| Extract from files            | ❌      | ✔️               |
| Run Python                    | ❌      | ✔️               |
| Modify images/video/audio     | ❌      | ✔️               |
| Create downloadable files     | ❌      | ✔️               |
| Automate multi-step workflows | ❌      | ✔️               |
| Work with structured data     | limited | ✔️               |

The difference is not just convenience; it's **automation**, **file processing**, and **end-to-end creation**.

---

## Why ETAC matters for you

- It gives you a clear mental map for designing tasks.
- It helps you break down complex workflows into manageable steps.
- It ensures you take advantage of Code Interpreter’s full power:
  - extraction from files
  - transformation via Python
  - high-level reasoning
  - creation of new artifacts
