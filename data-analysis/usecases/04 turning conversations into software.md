---
id: 04 turning conversations into software
aliases: []
tags: []
importance: 0
---

## Turning Conversations Into Software with Code Interpreter

### Core Idea

- Conversations in Code Interpreter can be transformed into standalone software.
- Especially valuable for programmers, but also useful for non-programmers working alongside developers.
- Enables rapid creation of specialized personal tools based on interactive workflows.

### Why Programmers Still Matter

- Generated code must be reviewed for safety and correctness.
- Large language models can produce errors or unsafe code.
- Non-programmers should not run generated programs without developer assistance.
- A human developer should:
  - read the code
  - verify it won't harm the system
  - ensure it meets requirements
  - test it safely (e.g., in a container)

### Example Workflow

- Original conversation: extract video frames, resize images, convert to grayscale, increase contrast, create an animated GIF, make a PowerPoint, generate a CSV catalog.
- Code Interpreter can:
  - assemble all these steps into a Python program
  - accept input paths via command-line arguments
  - output a ZIP containing the final program

### What the Generated Program Does

- extracts frames from a movie
- resizes frames
- converts to grayscale
- builds a PowerPoint with one frame per slide
- creates a CSV catalog of metadata
- attempts to create an animated GIF
- returns processed outputs in a structured folder

### Imperfections and the Role of the Developer

- Example issue: animated GIF functionality was missing.
- Developer can:
  - inspect the script
  - add missing features
  - debug and refine
  - verify safety

- Generated code serves as a _starting point_, not a finished product.

### How Conversations Become Requirements

- The sequence of interactions defines the features of the tool.
- Intermediate outputs act as checkpoints.
- By the final step, Code Interpreter simply stitches together the code it produced throughout the conversation.

### Benefits for Non-Programmers

- Can craft detailed requirements through an interactive demo.
- Can pass:
  - the conversation
  - the generated script
  - the desired outputs
    to a human developer.

- Developer can audit and finalize more quickly and cheaply than starting from scratch.

### Benefits for Programmers

- Rapid prototyping of utility tools.
- Automatically generated boilerplate saves time.
- Conversational flow accelerates requirement gathering and design.
- Code still must be tested and refined, but development starts much farther ahead.

### Caution and Best Practices

- Never run generated code without reading it first.
- Always test in a controlled environment if unsure.
- Treat AI-generated software like code from an unknown contractor:
  - review
  - test
  - validate functionality

### New Development Paradigm

- End-users shape requirements through interactive conversations.
- Code Interpreter generates an initial version of the software.
- Developers refine and finalize.
- Enables fast, inexpensive creation of small specialized tools.
