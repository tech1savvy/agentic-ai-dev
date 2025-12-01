This collection of documents provides a comprehensive guide to using AI for data analysis, with a strong focus on best practices, error handling, and effective workflows using tools like ChatGPT's Code Interpreter.

### Core Concepts and Best Practices:

*   **ACHIEVE Framework:** Use AI to **A**id coordination, **C**ut tedious tasks, **H**elp provide safety nets, **I**nspire creativity, and **E**nable ideas to scale. This human-centric model ensures AI supports rather than replaces human thinking.
*   **ETAC Workflow (Extract → Transform → AI → Create):** A mental model for structuring tasks. Use the tool to **Extract** data from files, **Transform** it (e.g., clean, resize), apply **AI** for analysis and reasoning, and **Create** new artifacts like presentations or ZIP files.
*   **Problem Selection:** Choose problems that are easy to check but hard to solve, where partial solutions are still valuable, and that support—not replace—human reasoning.
*   **Mental Model:** Think of the AI as a smart but fallible intern with no internet access who needs clear, step-by-step instructions and all necessary data provided upfront.
*   **Planning:** Employ either **human-led planning** (giving explicit steps) or **AI-led planning** (describing a goal and letting the AI create a plan). For complex tasks, use the **Flipped Interaction Pattern**, where the AI asks you questions to build a better plan.

### Error Identification and Handling:

*   **Hallucination Reduction:** To minimize fabricated information, force the AI to ground its analysis in the source text by using **identifiers** (like line numbers) or demanding direct **quotations**. Hallucinations are more likely when the output is much larger than the input.
*   **Test Cases:** Use real or synthetic data with known outcomes to verify the AI's logic and catch errors.
*   **Editing the Conversation:** If the AI makes a mistake, edit your prompt at the point of error rather than correcting it at the end. This cleans the conversational history and prevents the AI from repeating the same error.
*   **Alternate Approaches:** If the first attempt fails (e.g., a library doesn't work), explicitly ask the AI to "try alternate methods."

### Working with Different Data Types:

*   **Large Documents:** Break large documents into smaller chunks (pages, slides, or character counts) and process them incrementally. Create an **index** (a topic-to-page map) to enable targeted searches without reading the entire document every time.
*   **Structured Data (CSV, Excel):** This is the easiest data type for the AI to handle. The workflow involves reading the data, pulling a small slice to test alignment, visualizing with clear constraints, and transforming it step-by-step.
*   **Media Files (Images, Videos):** Use the AI to automate batch operations like resizing images, extracting video frames, converting formats, and creating new media like GIFs or PowerPoints.
*   **ZIP Archives:** Use ZIP files to efficiently upload or download large collections of files and preserve folder structures, which can act as an organizational hint for the AI.

### Key Interaction Patterns:

*   **GPT-4 vs. Python:** Know when to use the right tool. Use GPT-4 for tasks involving meaning, text, and reasoning. Use Python for tasks involving file manipulation, numbers, and computation.
*   **Visibility is Key:** Ensure all necessary information is visible in the conversation history. If the AI can "see" the data, its reasoning will be more accurate.
*   **"Continue/Proceed":** The AI will often pause during long tasks. Simply prompt it to "continue" or "proceed."
*   **From Conversation to Software:** The entire interactive process can be packaged into a standalone Python script, turning a conversational workflow into a reusable tool (with human oversight).