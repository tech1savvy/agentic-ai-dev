---
id: risks
aliases: []
tags: []
---

## Risk and Generative AI: When Use Becomes Inappropriate

When using generative AI, it is crucial to consider risk. These tools can produce plausible but wrong answers, so we must avoid using them in situations where a wrong answer could cause serious harm, especially to human beings.

High-risk areas include:

- human health and safety
- legal or financial decisions
- reputation or major life consequences

If a wrong answer could lead to serious damage, the use case is likely inappropriate.

## Example of High Risk: “Is It Safe for Me to Take Tylenol?”

Asking a model directly, _“Is it safe for me to take Tylenol?”_ is a risky and inappropriate use.

Reasons:

- the model does not know your full medical history
- it only knows what you type in the prompt (and here, that is almost nothing)
- it may hallucinate or oversimplify
- a wrong answer could lead to serious physical harm

This shows why generative AI should not be used to _decide_ personally risky medical actions.

## Why Missing Information Makes It Dangerous

Generative AI:

- relies entirely on the input you provide
- cannot see your full medical record, lab results, or doctor’s notes
- does not know your allergies, chronic conditions, or other medications

If:

- you leave out something important
- or the model makes a mistake

then its answer could recommend an action that harms you.
So we must design use cases where those mistakes cannot directly cause severe downstream harm.

## Shifting to a Safer Use: Helping You Talk to Your Doctor

Instead of asking:

- _“Is it safe for me to take Tylenol?”_

we can ask:

- _“What are some questions I might ask my healthcare provider before determining if Tylenol is safe to take given my health conditions?”_

This is a very different and much safer use.

Here, AI:

- does not decide what is safe
- instead helps you prepare for a conversation with a professional
- supports communication, not diagnosis or prescription

Examples of safer AI-generated questions:

- “Given my specific health conditions, is it safe for me to take Tylenol?”
- “Are there any interactions between Tylenol and my current medications?”
- “Are there safer alternatives for pain relief in my situation?”

These questions can:

- reveal gaps in the doctor’s information about you
- prompt the doctor to ask follow-up questions
- help you better understand the reasoning behind medical advice

## Comparing the Two Use Patterns

### Risky pattern

- user asks AI to decide a risky action (e.g., whether to take a medicine)
- the model lacks full context and may hallucinate
- if wrong, there could be serious harm to health, safety, or life

### Safer pattern

- user asks AI to generate questions or talking points
- a qualified human expert still makes the decision
- even if AI suggests a “bad” question, the worst likely outcome is the expert saying, “That’s not relevant”
- there is effectively no serious harm from a mistaken suggestion

In the second pattern, the human expert remains firmly in the loop.

## Designing Use Cases That Appropriately Handle Risk

Good, low-risk uses:

- AI helps generate questions
- AI helps organize thoughts before a consultation
- AI helps with communication, explanation drafts, or checklists
- any scenario where, if AI is wrong, a knowledgeable human will catch it before harm occurs

Bad, high-risk uses:

- AI directly decides what medical action you should take
- AI directly tells you whether a treatment, drug, or procedure is safe _for you_
- any scenario where a mistake flows straight into action without expert review

## Key Principle for Appropriate Use

When evaluating a use case, ask:

- _Am I using it like the first case, where a wrong answer could be profoundly harmful?_
- _Or like the second case, where even if it is wrong, there is essentially no real-world harm?_

Appropriate use:

- > keeps humans in the loop
- > avoids delegating high-stakes decisions to AI
- > shifts the tool toward supporting conversation, reflection, and understanding rather than making risky judgments
