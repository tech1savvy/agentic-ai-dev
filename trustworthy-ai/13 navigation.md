---
id: 13 navigation
aliases: []
tags: []
---

### Why navigation matters

- Navigation helps avoid the problem of AI generating incorrect or unsafe information.
- Instead of producing answers, the system identifies **where** in an app the correct information already exists.
- This approach is especially valuable when dealing with **sensitive data** such as healthcare records.

### The core idea

- Users ask natural-language questions.
- The AI does **not** generate the requested info.
- Instead, it maps the request to the correct screen or section in an existing app.
- The system may either:
  - reply with the screen name, or
  - automatically navigate to that screen.

### Why direct generation is unsafe

- Generating values like blood pressure, lab results, or appointment times introduces risks of hallucinations.
- Even with guardrails, distinguishing correct vs incorrect generated data is difficult.
- Users may not know whether generated medical values are wrong.
- A wrong navigation is simply an inconvenience;
  a wrong generated value can be harmful.

### Examples

- Asking “what is my blood pressure?”
  - Unsafe: AI generates numbers.
  - Safe: AI takes the user to the **vitals** screen or says the info isn’t in the app.

- Asking “when is my next appointment?”
  - Safe behavior: navigate to the appointments screen.
  - The app displays the real, authoritative data.

- Asking “what are my recent lab results?”
  - The AI can take the user to the **health tracker** or **lab results** screen.
  - If no results exist, the absence will be visible to the user without risk of misinformation.

### Why navigation is fundamentally safer

- Information displayed is always the real data from the system, not AI-generated text.
- If the AI misroutes to the wrong screen, the user can immediately see the mistake.
- Errors become minor usability issues rather than dangerous misinformation.
- Human judgment remains central because users visually verify the information on the screen.

### When navigation is especially appropriate

- Situations involving medical, financial, legal, or personal data.
- Any scenario where accuracy is critical and AI must not fabricate values.
- Systems where data already exists but the interface is complex or unintuitive.

### Benefits for users

- Faster access to the correct location without manually clicking through menus.
- Clear feedback when something isn’t in the system at all.
- Reduced frustration from searching through unfamiliar interfaces.

### Conceptual summary

- Navigation reframes the problem:
  instead of answering, AI _guides_.
- It leverages AI’s strength in understanding natural language while avoiding the risk of generating sensitive content.
- Humans remain in control by reviewing the true data directly from the source.
- This makes navigation a robust, low-risk pattern for integrating generative AI into systems that involve crucial or sensitive information.
