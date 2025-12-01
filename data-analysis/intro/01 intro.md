---
id: intro
aliases: []
tags: []
---

# Reading Complex Documents

# Applying One Document to Another

- Code Interpreter can apply the logic of one document to a secondary document.
- Example workflow:
  - Upload travel reimbursement policy
  - Upload a rental car receipt
  - Ask the model to verify compliance

- The model identifies issues such as disallowed insurance charges (e.g., collision damage waiver) based on the policy text.

# Working with PDFs and Data Extraction

- Code Interpreter can extract text from multipage PDFs.
- Each page can be converted into separate text files or cleaned datasets.
- After extracting data from a page (such as enrollment numbers), you can:
  - Request a summary
  - Convert extracted data into Excel format
  - Perform analysis directly inside ChatGPT

# Automatic Data Visualization

- The model can generate visualizations automatically and choose meaningful chart types.
- Example visualizations produced:
  - Bar plots
  - Pie charts
  - Heat maps
  - Line plots

- No need to specify exact axes, colors, or styles; the model infers what is interesting.

# Converting Outputs into Presentations

- You can upload a slide template (PowerPoint).
- Ask Code Interpreter to:
  - Save visualizations as image files
  - Insert them into slides
  - Add descriptive text in designated text boxes

- The result is a structured presentation with automated analytics and explanations.

# Behind-the-Scenes: Tool Creation

- When Code Interpreter runs, a small grey progress box appears.
- This indicates the system is writing temporary code to solve tasks.
- It may generate:
  - Python scripts
  - File processing tools
  - Visualization routines
  - Conversion utilities

- This behavior is compared to a shovel jumping out of your hands, crafting a pickaxe, solving a problem, and returning to you.
- In essence, the tool builds tools for itself.
