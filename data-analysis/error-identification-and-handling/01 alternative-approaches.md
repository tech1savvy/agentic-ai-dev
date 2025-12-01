---
id: 01 alternative-approaches
aliases: []
tags: []
---

## Alternate methods pattern (when the first attempt fails)

### Core idea

- Code Interpreter will sometimes **fail on its first approach**:
  - PDF text extraction doesn’t work with chosen library.
  - Some files can’t be read or parsed.
  - A step in the plan breaks or gives incomplete results.

- Instead of stopping, you explicitly ask it to:
  - **“Try alternate methods”**
  - and optionally give hints for what those methods could be.
