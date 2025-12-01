---
id: correctness-cost
aliases: []
tags: []
---

## When Correctness Matters in Generative AI

A core requirement for using generative AI in scenarios where correctness is important is the ability to verify the answer easily. The evaluation process must be cheaper, faster, or simpler than generating the correct answer ourselves.

If checking correctness is difficult, expensive, or requires specialized expertise, the use case becomes inappropriate.

## Cost of Verification vs Cost of Generation

The key question is:

> [!important] Is it cheaper to verify the AI-generated answer than to produce the answer manually?

Suitable use cases:

- AI generates the answer
- Human quickly verifies it with minimal effort
- Verification does not require deep expertise

Inappropriate use cases:

- AI generates an answer
- Human needs expertise or extensive research to verify it
- Verification effort equals or exceeds the effort required to manually produce the answer

## Example: Translating “Computer Science” into Babylonian Cuneiform

This example demonstrates why some tasks are poor fits for generative AI.

### Why the use case fails

- The user is **not an expert** in Babylonian cuneiform.
- The model produces a transliteration with disclaimers about accuracy and stylistic variation.
- The output consists of symbols that _look_ like cuneiform, but the user cannot determine if they are correct.

### Difficulty of verification

To fact-check the translation, the user must:

1. Consult authoritative references or libraries
2. Learn about ancient scripts
3. Ultimately speak to an actual expert

This verification process:

- requires high expertise
- takes substantial time
- may be as difficult as producing the correct translation directly

Thus, the cost of verification is equal to or higher than the cost of producing the answer from scratch.

## Why This Is an Inappropriate Use Case

When correctness matters and easy verification is impossible:

- AI output becomes unreliable
- the user risks accepting incorrect or misleading information
- the benefit of generation disappears because the validation burden is too high

In such cases, the better solution is to **consult a qualified human expert** directly rather than relying on generative AI.

## Guideline for Evaluating Use Cases

### Use generative AI when:

- correctness is important
- verifying correctness is cheap, fast, and unambiguous

### Avoid generative AI when:

- correctness is important
- verifying correctness requires deep expertise, extensive research, or external specialists

> [!NOTE] If a task demands accuracy and verification is difficult, AI should not be used.
