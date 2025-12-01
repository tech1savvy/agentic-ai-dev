---
id: 06 identifiers and source quotations
aliases: []
tags: []
---

## Techniques to Reduce Hallucinations When Analyzing Documents

### Understanding Hallucination

- Occurs when a model introduces information not present in the source text.
- A risk when performing document-based analysis because the goal is to keep output aligned with the provided material rather than training-data guesses.
- Important in contexts like tax forms, transcripts, or structured/unstructured documents.

---

## Technique 1: Using Identifiers for Consistency Checks

### Purpose

- Ensures each statement in the output can be traced back to a specific location in the document.
- Helps verify whether the model is accurately referencing the source.

### How Identifiers Help

- They act as anchors (e.g., “1a”, “2c”, “Section 3.1”, page/line numbers).
- You can manually compare model output with the original document.
- Useful for structured forms such as IRS Form 1040.

### Requirements

- Document must expose identifiable segments:
  - Section numbers
  - Line numbers
  - Page numbers
  - Paragraph labels

- If the document does not already contain identifiers, enrich it:
  - Break the text into lines with numbers
  - Provide numbered chunks
  - Ask the model to use those numbers in its reasoning or answers

### Workflow Example

1. Upload a form or structured document.
2. Ask the model to list “prompts for information + corresponding identifiers.”
3. Cross-check identifiers (e.g., “Line 1a”) against the real form.
4. Detect mismatches or hallucinated elements.

---

## Technique 2: Using Quotations From the Source Document

### Purpose

- Works when identifiers do not exist (e.g., raw transcripts).
- Forces the model to justify each claim with a direct quote.

### How It Works

- Ask the model to:
  - Produce an outline or summary.
  - Provide supporting quotations under each bullet point.

- Quotations allow manual validation:
  - Check if the quote exists
  - Check if it genuinely supports the claim

### Benefits

- Reveals invented content:
  - If the model cannot find a quote, it must state so.
  - Missing quotes indicate hallucination or extrapolation.

- Highlights new ideas inserted by the model that did not appear in the original text.

### Example Use Case

- You generate an outline from a transcript.
- Then request: “Provide quotations from the transcript that support each outline item.”
- Model indicates sections where no quote exists, helping you remove or adjust fabricated points.

---

## Choosing Between Identifiers and Quotations

### Identifiers

- Best for structured documents.
- Useful when exact positions matter (forms, legal text, technical specs).
- Enables strong consistency checks.

### Quotations

- Best for unstructured or raw documents (transcripts, notes, essays).
- Offers flexible but still verifiable grounding.
- Highlights unsupported or vaguely supported statements.

---

## General Guidance for Reducing Mistakes in Document Work

- Ensure the model outputs references back to the material (identifiers or quotes).
- Use enriched documents when necessary: numbered lines, chunk labels, section tags.
- Perform consistency checks by manually validating a sample.
- Look for missing quotes or identifiers as signals of potential hallucination.
- Use these techniques when the source of truth is strictly the provided documents.

---

If you'd like, I can turn this into a more concise cheat-sheet, a workflow diagram, or adapt it for a course/lecture.
