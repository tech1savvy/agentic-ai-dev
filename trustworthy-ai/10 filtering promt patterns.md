---
id: 10 filtering promt patterns
aliases: []
tags: []
---

## Filtering Patterns

## 1. Simple Filter Pattern

**Instruction format:**
Filter the following X to include or remove Y.
Return only the filtered subset.

**Example:**

```
Filter this list of movies to only include those released after 2010:

Forrest Gump, 1994
The Godfather, 1972
Inception, 2010
Toy Story, 1995
The Matrix, 1999
Frozen, 2013
```

## 2. Semantic Filter Pattern

**Instruction format:**
Filter the following information to remove X.
Explain what you removed and why.
Provide the filtered output and keep original identifiers.

**Example:**

```
Filter this list of movies to remove movies where the leading actors use regional accents that are not their normal accent.
Explain what you are removing and why.
Provide the filtered information with original movie IDs included:

M1. Forrest Gump, 1994
M2. The Godfather, 1972
M3. Inception, 2010
M4. Toy Story, 1995
M5. The Matrix, 1999
M6. Frozen, 2013
```

## 3. Summarize and Cite Pattern

**Instruction format:**
Summarize the key points from the information.
After each summary sentence, cite supporting IDs or provide quotations.

**Example:**

```
Summarize the key points from the following customer reviews. After each sentence, cite the review IDs:

R1. The food was delicious and the service was great. 5 stars!
R2. Horrible experience. The staff was rude and the food was cold. 1 star.
R3. Everything was pretty good but nothing special. 3 stars.
R4. I go here all the time. Consistently good food and friendly waiters. Highly recommend!
```
