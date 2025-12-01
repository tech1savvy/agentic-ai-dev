---
id: 05 make it pretend intern
aliases: []
tags: []
---

## Mental model: code interpreter as an intern

- Think of code interpreter as:
  - a very smart intern
  - working on their own computer
  - with no internet access
  - with a limited set of installed tools

- They:
  - can read and interpret documents
  - can write and run code (Python)
  - can do data analysis and visualizations
  - can manipulate and generate files for you

---

## Key limitations of the “intern”

### limited computer and tools

- No access to:
  - your computer’s filesystem
  - the public internet

- Can only work with:
  - the files you upload into the current conversation
  - the tools available in their sandbox (e.g., Python libraries, basic system utilities)

### makes mistakes

- The intern is smart but fallible.
- You must:
  - read results critically
  - check numbers, logic, and conclusions
  - treat it as “first draft” help, not unquestionable truth

### limited memory per conversation

- Remembers context only within the current chat thread.
- If you:
  - start a new conversation, past files and instructions are gone
  - walk away and come back with a brand new chat, the intern “forgets” previous work

- Practical implication:
  - try to complete a whole task within one conversation
  - don’t expect it to “pick up where it left off” in a different chat

---

## How to work with this intern effectively

### 1. give it the data it needs

- Since it can’t see your computer or the internet:
  - upload files (ZIP, PDFs, docs, images, CSVs, etc.)
  - describe any crucial context explicitly

- Example:
  - upload a zip of messy files
  - tell it: “These are files from my computer. Help organize them.”

### 2. break tasks into clear steps

- Don’t just say: “Organize my files.”

- Instead, define sub-tasks, for example:
  1. Open and read each file, and create a short summary.
  2. Propose a folder structure that better organizes the files.
  3. Propose better file names using only A–Z, 0–9, keeping extensions.
  4. Show me the proposed folder names, file names, and structure.

- This:
  - reduces ambiguity
  - gives the intern a process
  - makes it easier to check each step

### 3. ask it to understand the data first

- Typical first step after uploading a file or zip:
  - “Read these files and summarize them.”
  - “List all the columns in this dataset.”
  - “Outline what’s in each document.”

- This helps both you and the intern:
  - confirm what’s actually in the files
  - catch extraction problems early (e.g., PDFs with non-selectable text)

---

## How code interpreter uses Python

- For many tasks, the intern decides:
  - some parts it can do “in its head” (pure reasoning / text)
  - some parts need actual software (Python code)

- When it writes software:
  - you see gray blocks: this is Python code it generated
  - it then runs that code to:
    - extract text
    - parse files
    - reorganize data
    - build outputs (CSVs, zips, charts, etc.)

- You can:
  - ignore the code and just look at results
  - or inspect the code if you want more control or debugging

---

## feedback loop and error handling

- The intern often:
  - explains what it’s doing
  - lists files it found
  - notes limitations (e.g., “text extraction from this PDF failed”)

- It is “looking for feedback”:
  - shows its intermediate thinking and results
  - expects you to correct or refine its approach

- When results aren’t good enough:
  - give feedback and ask it to try again
  - examples:
    - “Don’t just put these into ‘other’. Try alternate methods to understand them.”
    - “Look at the file names and try again.”
    - “Try other ways of extracting text from PDFs.”

- Often, a second or third attempt (with more guidance) yields much better organization or analysis.

---

## step-by-step example: organizing a zip of files

1. upload a zip file with messy documents.
2. prompt example:
   - “I need your help organizing the files in the uploaded zip:
     1. Read and summarize each file.
     2. Propose a better folder structure.
     3. Propose better file names (A–Z, 0–9 only, keep extensions).
     4. Show me the proposed folder names, structures, and file names.”

3. code interpreter:
   - extracts the zip and lists contents
   - reads each file, summarizes content
   - notes any extraction issues (e.g., PDFs without selectable text)
   - proposes folder structure and new file names

4. you:
   - review the proposal
   - give feedback (e.g., “try again for the ‘other’ category using filenames”)

5. it:
   - refines categorization
   - improves folder structure and reduces “other”

Once you’re happy with the organization:

- final prompt:
  - “This looks good. Create a zip with the files in this structure so I can download it.”

- result:
  - code interpreter builds a new zip with:
    - proposed folders
    - renamed files

  - you download and adopt that structure on your own machine

---

## general workflow pattern to remember

1. start a single conversation for the task.
2. upload all relevant data (files, zips, etc.).
3. ask it to inspect and summarize first.
4. break the overall goal into step-by-step sub-tasks.
5. watch its intermediate outputs and limitations.
6. give feedback and ask it to try alternate methods if needed.
7. when satisfied, ask it to create downloadable artifacts:
   - zip files
   - CSVs
   - Excel workbooks
   - images
   - reports, etc.

This is how to “manage your intern” so you consistently get useful, trustworthy results from code interpreter.
