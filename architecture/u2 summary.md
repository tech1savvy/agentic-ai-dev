---
id: u2 summary
aliases: []
tags: []
---

### Core Concepts

- **Prompts as Computation:** Prompts are not just for chat; they are fundamental computational operations. They can encapsulate complex logic in natural language, enabling agents to perform tasks like data generation, organization, and policy application without traditional coding.
- **Bridging the Data Gap:** AI agents, through prompts, can bridge the gap between messy, unstructured real-world data (text, images) and the structured formats (like JSON) required by computational systems and APIs.
- **Context is Critical:** Generative AI has broad general knowledge but lacks specific, real-time awareness. Providing rich, detailed, and continuously updated context about the task, environment, and goals is crucial for accurate and effective agent performance.

### Agent Design & Architecture

- **MATE Principles:** A set of design principles for creating efficient and reliable agents:
  - **M**odel Efficiency: Use the most appropriate, not necessarily the most powerful, model for a task.
  - **A**ction Specificity: Design tools to be narrow and specific, not generic.
  - **T**oken Efficiency: Keep prompts and data concise to reduce cost and improve reasoning.
  - **E**nvironment Safety: Ensure agent actions are safe, idempotent, and reversible.
- **Dependency Injection:** Simplify tool interfaces by having them internally access necessary context (like credentials or session IDs) instead of requiring the agent to pass them as parameters. This reduces the agent's cognitive load.
- **Self-Prompting:** An agent can "prompt itself" by calling specialized, prompt-based tools. This keeps the agent's core logic focused on orchestration while leveraging the LLM's power for expert reasoning in a modular way.

### Improving Agent Reasoning and Planning

- **Up-Front Planning & Chain-of-Thought (CoT):** Encourage the model to "think step-by-step" to break down complex problems into smaller, sequential reasoning steps before execution. This improves accuracy and provides transparency.
- **In-Context Learning:** Instead of explicit instructions, agents can learn by example. Providing a few examples of a problem being solved correctly helps the model understand the task and desired output format.
- **Execution Styles:**
  - **Hybrid Planning:** A mix of ahead-of-time planning for speed and predictability, with the ability to switch to a step-by-step adaptive loop if errors occur.
  - **In-Loop Planning:** To prevent the agent from "drifting" or losing track of its goal in long-running tasks, the plan should be periodically reinforced or summarized within the execution loop.
- **Capability Pattern:** Extend an agent's core execution loop with modular behaviors (capabilities) without changing the core code, similar to middleware in web frameworks.

### Multi-Agent Systems

- **Coordinator/Specialist Model:** Instead of one monolithic agent, design a system with a "coordinator" agent that manages the overall task and delegates sub-tasks to specialized agents with narrow, focused tools and instructions.
- **Interaction & Memory Patterns:**
  - **Message Passing:** One agent sends a task description to another and gets a result back.
  - **Shared Memory:** Agents share a common memory or context stream, allowing them to see history and contribute iteratively. This can be a full handoff of memory or a reflection of the process.
- **Removing Noise:** To manage token limits and focus agent attention, a calling agent can pass a list of memory item IDs instead of the full content. The receiving agent's system then "inflates" these IDs back into the full context needed for the task.

### Persona and Advanced Patterns

- **Persona as an Abstraction:** A persona defines an agent's identity, behavior, and capabilities (e.g., "expert financial analyst"). It's a token-efficient way to leverage a model's existing knowledge of a role without extensive programming.
- **Multi-Persona Agents:** Use the persona pattern to create lightweight multi-agent systems where different "personas" are encapsulated as tools that can be called upon by a primary agent.
- **Document-as-Implementation:** Instead of coding logic from documents (e.g., company policies), the system allows the AI to read and interpret the natural language documents directly at runtime. This makes the system more dynamic, traceable, and easier to update by non-developers.
