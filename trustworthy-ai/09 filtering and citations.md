---
id: 09 filtering and citations
aliases: []
tags: []
---

# Filtering with Generative AI

## Concept of filtering

- Filtering is the process of taking a **set of information the user is already allowed to access** and reducing it to a smaller, relevant subset.
- It is **not** about deciding whether the user should have access to sensitive information (e.g., private data).
- Instead, it **augments human reasoning** by helping extract the most relevant material from a large set.

## Why filtering is appropriate for generative AI

- The model works only with what the user provides, making it **traceable and controllable**.
- The output is a **subset** of the input, which is easy to validate.
- The downstream task typically carries **low risk**, such as organizing papers or highlighting relevant sections.

## Citation misconception

- The claim that generative AI “can’t cite sources” is inaccurate.
- It **can** cite correctly **when the citations come from the user**.
- It fails only when asked to produce citations **without being given source material**, since it cannot guarantee origin.

## Example: filtering academic citations

- When given a collection of real citations, the model can:
  - Identify which ones relate to a topic (e.g., health care).
  - Return a filtered list that precisely references the original items.

- This works because the model is not inventing citations; it is **operating on provided data**.

## Importance of identifiers

- Filtering becomes safer and easier to check when original material includes:
  - Line numbers
  - IDs
  - Page numbers
  - Unique markers

- After filtering, a user can verify each item by matching these identifiers back to the source.

## Fact-checking filtered outputs

- Since the output is a subset, correctness is checked by confirming:
  - Every returned item actually existed in the original list.

- This keeps validation simple and reduces risk of hallucinations affecting decisions.

## Filtering with text lines

- Adding line numbers to text allows the model to:
  - Pull only lines related to a concept (e.g., “prompt”).
  - Return each result **with its original line number**.

- This enables extremely fast human or automated verification.

## Summarization as a transformation

- Summarization is related but riskier:
  - It involves _filtering plus transformation_.
  - Transformations increase the chance of misinterpretation.

- However, it becomes safer when the summary includes:
  - Quotes
  - Line numbers
  - Pointers back to source material

- This preserves **traceability**, supporting correctness checking.

## Example: traceable summarization

- A model can produce a summary of “what a prompt is”.
- Under each summary sentence, it includes:
  - The exact lines it used
  - Direct quotations

- This allows verification of both:
  - Whether the lines exist
  - Whether they truly support the summary

## Appropriate vs. inappropriate uses

### Appropriate

- Filtering research papers
- Extracting relevant sections from text
- Creating traceable summaries for learning
- Supporting reasoning in low-risk environments (education, research)

### Inappropriate

- Deciding if sensitive information should be revealed
- Making medical, legal, or hazardous decisions on behalf of the user
- Generating independent citations without source material

## Core principles for safe filtering

1. **User must already be allowed to see the input.**
2. **Model only reduces or reorganizes the given information.**
3. **Output must be traceable back to the input.**
4. **Human-critical decisions require human professionals.**
