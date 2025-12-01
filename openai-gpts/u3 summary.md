---
id: summary
aliases: []
tags: []
---

### Core Concepts of Custom GPTs

- **Custom GPTs & Instructions:** You can create tailored conversational assistants by providing them with background knowledge, persistent custom instructions, and "future instructions" to shape their behavior upfront. This allows for personalization and consistent tone across conversations without needing to restate context.
- **External Tools (Actions):** Custom GPTs can be extended to use external tools like web browsing, image generation, code interpreters, and custom APIs to perform a wider range of tasks.
- **Retrieval-Augmented Generation (RAG):** RAG enhances LLMs by connecting them to external, up-to-date knowledge bases. It works by retrieving relevant documents via semantic search and adding that information to the prompt, allowing the model to generate responses grounded in current and specific data, which reduces hallucinations.

### The CAPITAL Framework

This framework provides seven dimensions for fine-tuning a GPT's conversational style:

- **C**onfidence: How assertive or cautious it sounds.
- **A**micability: The level of warmth and friendliness.
- **P**rofessionalism: The degree of formality in its language.
- **I**nteractivity: How much it encourages user engagement.
- **T**ransparency: How openly it shares its reasoning and sources.
- **A**daptability: Whether it adjusts to the user's tone or remains consistent.
- **L**exicography: The complexity of its vocabulary.

### Development and Quality Assurance

- **Benchmarking and Testing:** To ensure a custom GPT performs well after modifications, it's crucial to use benchmarks. This involves creating test cases with user prompts, expected answers, and a clear rubric to score the quality of the output. This process helps detect performance regressions.

### Advanced Strategies for Interaction and Safety

These patterns focus on handling ambiguity, improving user interaction, and ensuring reliable outputs.

#### 1. Handling Ambiguity and Uncertainty

- **Define Boundaries:** Set clear guardrails on what the GPT will and will not do to prevent misuse or out-of-scope requests.
- **Absence of Knowledge:** When the knowledge base is incomplete or a policy is unclear, the GPT should have a predefined "escape valve," such as refusing to answer, suggesting approved alternatives, or directing the user to a human expert.
- **Concept Mapping:** If a user's terminology doesn't map clearly to the knowledge base, the GPT should state the answer is unclear and guide the user to rephrase their query using recognized terms.
- **Knowledge Conflict Resolution:** Implement a strategy for when multiple documents conflict, such as layering policies (older rules apply unless overridden) or strict supersession (only the newest policy is valid).

#### 2. Improving Input and Reasoning

- **Question Refinement Pattern:** The GPT automatically rephrases a user's vague question into a clearer one and confirms it with the user before answering.
- **Cognitive Verifier Pattern:** The GPT breaks down a complex query into several smaller sub-questions, answers them individually, and then synthesizes the results into a final, well-reasoned response.
- **Information-First:** To avoid hallucination, the GPT should always prioritize gathering sufficient information (from documents, user context, preferences) before attempting to provide a solution.

#### 3. Structuring the Interaction

- **Flipped Interaction Pattern:** Instead of the user providing all the information, the GPT leads the conversation by asking guiding questions until it has enough context to act.
- **Menu Action Pattern:** Offer pre-defined commands (e.g., `/email`, `/options`) that users can invoke anytime to trigger specific workflows, improving efficiency.
- **User Customization:** Use the flipped interaction pattern to ask users if they want to enable or disable certain features (like FAQ generation) at the start of a session.

#### 4. Ensuring Trust and Verifiability

- **Cite Knowledge:** Increase trust by having the GPT pull direct quotations from source documents and provide page numbers or section identifiers.
- **Template Pattern:** Use structured output formats (e.g., using Markdown and placeholders like `<answer>`) to control the layout and ensure consistency in responses.
- **Provide a Human "Escape Valve":** Always include a way for the user to contact a human expert or find other resources, recognizing that AI is not always sufficient.
