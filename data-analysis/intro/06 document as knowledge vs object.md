---
id: 6
aliases: []
tags: []
---

## Documents in code interpreter: two mental models

When you upload a “document” (any file) to code interpreter, you should decide how you want to use it.
That decision changes how you interact with it.

High-level question:
Are you treating the file as:

1. a document as an object (file to operate on), or
2. a document as knowledge (content to understand and analyze)?

---

## 1. Document as an object (file to operate on)

You are focused on the file itself, not its meaning.

Typical operations:

- rename a file
- move or copy files
- delete files
- concatenate/merge files
- crop an image
- resize an image
- convert from one format to another
- package files into a zip for download

Characteristics:

- You think about the file like an item in a filesystem.
- The interaction pattern is more straightforward:
  - “Rename these files according to this pattern…”
  - “Resize this image to 1024×1024…”
  - “Merge these PDFs into one file…”

Goal:

- Change the file itself.
- Get back a new/updated file to download.

---

## 2. Document as knowledge (content to understand and analyze)

You are focused on the information inside the file, especially text / language.

Typical operations:

- read / interpret the text
- summarize content
- outline structure
- search within the document (e.g., find mentions of X)
- extract specific information (names, dates, data, concepts)
- analyze arguments, sentiment, or themes
- compare content across multiple documents

Examples:

- “Summarize this research paper.”
- “Extract all dates and events from this report.”
- “Search these documents for references to GDPR and summarize them.”

Characteristics:

- You treat the document as a source of knowledge for GPT-4.
- You rely on the language model’s understanding of text.
- The interaction pattern must be more careful and explicit because:
  - extraction can be lossy or incomplete
  - mis-interpretation of language leads to bad analysis
  - you need to ensure the representation of the knowledge is correct
