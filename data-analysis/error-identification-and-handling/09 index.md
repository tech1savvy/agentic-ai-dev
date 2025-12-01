---
id: 09 index
aliases: []
tags: []
---

## Targeted search in large documents with Code Interpreter

### Why indexing is needed

- Large documents (policies, reports, books) are often:
  - Too big to fit into a single prompt.
  - Already split into pages / sections / files.

- We rarely want to:
  - Process every page in detail every time.

- Instead, we need a way to:
  - Jump directly to the few pages or chunks that contain the answer.
  - Mimic how humans use a table of contents, index, or search.

---

## Simple keyword search vs indexed search

### Direct keyword search (when you know the terms)

- Code interpreter can:
  - Use Python to search text files for exact keywords.
  - Load only the pages/chunks that match.

- Works well when:
  - You know the exact wording used in the document.

### Limitations

- Fails when:
  - You do not know the exact terms.
  - The document uses different phrasing (e.g. “non-conventional lodging” instead of “Airbnb”).

---

## Building a policy index from a document

### Example setup

- Document: Vanderbilt travel policy.
- Preprocessing:
  - Break the PDF into pages.
  - Each page = one text file (e.g. `page_1.txt`, `page_2.txt`, …).

### Index construction prompt

- Ask code interpreter something like:
  - “Analyze each page and build a policy search index that maps travel policy topics to pages.”

- Resulting index (conceptual):
  - reimbursement → pages [2, 3]
  - air travel → pages [3, 5]
  - car rental → pages [4, 6]
  - international travel → pages [5, 8]
  - lodging → pages [4, 7]
  - meals → pages [6, 7]
  - mileage → pages [3, 6]

This becomes a topic-to-pages map that the model can reuse.

---

## Using the index to answer questions

### Example: Airbnb reimbursement

- Question:
  - “Using your index, read the policies related to staying in an Airbnb and tell me if I can get reimbursed if the cost is less than the average hotel in the same city.”

- What code interpreter does:
  1. Recognizes “Airbnb” as “non-conventional lodging”.
  2. Looks up “lodging” in the index.
  3. Finds that lodging is on pages 4 and 7.
  4. Uses Python to read page 4 and page 7 text.
  5. Extracts relevant policy lines and answers the question.

- Example extracted idea:
  - Non-conventional lodging (e.g. Airbnb, HomeAway) can be allowable travel expenses under certain conditions.

### Another example: taxi breakdown abroad

- Question around:
  - Being in a foreign country, taxi breaking down, reimbursement rules.

- Internal flow:
  - Index tells the model which pages mention:
    - car rental
    - mileage
    - ground transportation

  - Model reads only those pages and pulls the relevant rules.

---

## What the index enables technically

- When you say:
  - “Using your index, read the policies related to X…”

- Code interpreter:
  - Maps X → one or more topics in the index.
  - Loads only the corresponding pages from disk.
  - Uses that smaller subset of text to reason and answer.

- Example from the transcript:
  - For Airbnb:
    - Index: lodging → pages 4, 7.
    - Python code: open page_4.txt and page_7.txt.
    - Then answer based on those.

---

## Reusing work: do not rebuild the index every time

### Indexing cost

- Building the index the first time:
  - Requires reading and scanning every page.
  - Can be slow and token-expensive.

- But once built, it is reusable.

### Strategy

- After building:
  - Save the index as `index.txt` (or similar).
  - Save all per-page text files to disk.
  - Optionally zip them:
    - `pages/` folder with page text files.
    - `index.txt` with topic → pages mapping.

- Next time you work with the same document:
  - Upload the zip containing:
    - all page text files
    - the index

  - In your prompt, say:
    - “Use index.txt to determine which pages to load for questions about X.”

  - The model:
    - Skips reprocessing the original PDF.
    - Immediately uses the prepared index and page files.

---

## Organizing by folders and topics

- You can refine organization further:
  - Ask code interpreter to:
    - Create folders by topic:
      - `lodging/` with pages 4 and 7.
      - `air_travel/` with relevant pages.
      - `car_rental/` with its pages.

  - Compress these folders into a zip.

- On future sessions:
  - Upload the zip.
  - Ask:
    - “Look in the folder relevant to lodging and answer this question…”

  - Model can:
    - Quickly see there is a `lodging/` folder.
    - Read those pages only.

---

## Key principles to remember

- Break big documents into smaller units (pages/sections) first.
- Build a reusable index:
  - Topic → pages/sections/chunks.

- Use the index to:
  - Load only the relevant parts of the document when answering questions.

- Save intermediate artifacts:
  - Page text files.
  - Index file(s).
  - Optionally, topic-based folders and zip archives.

- Reuse these artifacts in later conversations instead of restarting from the raw original document.
