---
id: not-a-source-of-facts
aliases: []
tags: []
---

## Generative AI Is Not a Source of Facts

### Why People Misuse It

- Many users treat generative AI like a search engine because they type into a text box and expect factual results.
- Search engines retrieve facts; generative models produce text that _sounds_ factual but may not be accurate.
- These systems were not designed to be standalone fact databases.

### Generation vs Navigation

- > Generative AI can help you _navigate_ toward facts, not _generate_ them reliably.
- Navigation means:
  - retrieving real documents,
  - summarizing them,
  - pointing users to where true information exists,
  - grounding answers in supplied data.
- Generation means:
  - creating text from internal patterns,
  - inventing facts when unsure,
  - mixing truth with assumptions.

### Example: Query About Jules White

- Asking the model for factual information about “Jules White at Vanderbilt University” produced:
  - Incorrect job title
  - Incorrect career timeline
  - Fabricated achievements
- When asked which facts the answer depended on, the model listed:
  - job title (incorrect)
  - university reputation (correct)
  - hiring date (incorrect)
- This demonstrates that the model confidently creates factual-looking errors.

### Why This Happens

- The model uses patterns from training, which may be outdated or partially correct.
- It fills gaps with plausible-sounding details.
- Without external verification, fabricated statements look authoritative.

### Using AI Correctly for Facts

- Do not ask it to _generate_ facts.
- Instead:
  - provide real data and ask it to summarize,
  - use retrieval tools that supply verified documents,
  - constrain it to information you give directly,
  - use it to point toward sources, not invent them.

### How Search Enhancement Works

- Modern “AI-powered search” retrieves real documents.
- These documents are then passed into the model.
- The model summarizes or explains them relative to the user’s question.
- The model is not inventing facts; it is processing provided facts.

### Medical App Analogy

- If a medical app asks the model: “Tell me about my last doctor’s visit,” it may generate fictional medical details.
- Correct usage:
  - Ask the model to identify _which screen_ in the app contains the user’s visit information.
  - Then navigate the user there.
- This prevents the generation of false medical data while still using AI’s reasoning abilities.

### Navigation Reduces Risk

- If the model takes the user to an incorrect screen, the facts themselves remain real.
- If the model generates fake facts, the user may believe them and make unsafe decisions.
- Navigation errors are less harmful than factual fabrications.

### Safe Fact-Handling Patterns

- Summarize real documents you supply.
- Restrict answers to given data and forbid speculation.
- Ask for references only when you provide actual citations.
- Use retrieval-augmented systems instead of pure text generation.

### Key Principle

- > Generative AI produces _text_, not _truth_.
- Use it for reasoning, structuring, summarizing, and navigating—not as a replacement for verifiable factual sources.
