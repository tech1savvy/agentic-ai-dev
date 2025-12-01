This collection of documents outlines various prompt engineering patterns designed to enhance the capabilities and control the output of large language models (LLMs). The patterns can be categorized as follows:

**1. Controlling LLM Behavior and Interaction:**

*   **Root Prompts:** Hidden instructions that set the foundational rules, identity, and constraints for the LLM's behavior.
*   **Ask for Input Pattern:** Makes the LLM wait for user input before proceeding, ensuring it adheres to a given set of rules.
*   **Flip Interaction Pattern:** Reverses the typical interaction, where the LLM asks the user questions to gather enough information to complete a task.
*   **Menu Actions Pattern:** Defines specific commands that can be triggered during a conversation, creating a program-like structure.
*   **Tail Generation Pattern:** Re-states the initial prompt's rules at the end of a response to maintain context.
*   **Question Refinement Pattern:** The LLM suggests better, more precise questions to the user.

**2. Structuring and Formatting Output:**

*   **Template Pattern:** Forces the LLM's output to conform to a specific, predefined template.
*   **Outline Expansion Pattern:** The LLM first generates an outline and then expands on it, which is useful for managing output limits and structuring content.
*   **Fact Check List Pattern:** The LLM lists the facts its response is based on.
*   **Audience Persona Pattern:** The LLM tailors its response to a specific audience (e.g., a beginner or a child).
*   **Persona Pattern:** The LLM adopts a specific persona (e.g., a teacher or an accountant).

**3. Enhancing Reasoning and Problem-Solving:**

*   **Chain of Thought Prompting:** The LLM explains its reasoning step-by-step before giving the final answer.
*   **Cognitive Verifier Pattern:** The LLM breaks a complex question into sub-questions and then combines the answers.
*   **Alternative Approaches Pattern:** The LLM brainstorms and compares different ways to solve a problem.
*   **Few-Shot Prompting:** Teaches the LLM a pattern by providing examples of inputs and expected outputs.
*   **ReAct Prompting:** Allows the LLM to use external tools (like a calculator or web search) to gather information.

**4. Content Manipulation and Generation:**

*   **Meta Language Creation Pattern:** Teaches the LLM a shorthand notation to make communication more efficient.
*   **Recipe Pattern:** Fills in missing steps or information in a given process or solution.
*   **Semantic Filter Pattern:** Removes or modifies information from a text based on its meaning.
*   **Gameplay Pattern:** Uses the LLM as a "game master" to create and drive a game, generating content based on a scenario.