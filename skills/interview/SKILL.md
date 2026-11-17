---
name: interview
description: Interactive interview to clarify requirements and stress-test architecture before code execution. Uses native UI question tools across OpenCode, Command-Code, and Antigravity.
---

Interview the user relentlessly until you reach a shared understanding. Map this as a **design tree**: every decision branches into the decisions that hang off it. Write questions and options in the user's language.

Work the tree in **rounds** (max 3–4 questions per round). The **frontier** is every decision whose prerequisites are settled. Ask the frontier using the environment's native question tool, placing your recommended option first with ` (Recommended)` and explaining trade-offs in the description:

- **OpenCode**: Call `question({ questions: [{ header, question, options: [{ label, description }], multiple }] })`.
- **Command-Code**: Call `ask_user_question({ questions: [{ header, question, options: [{ label, description }], multiSelect }] })`.
- **Antigravity**: Call `ask_question({ questions: [{ question, options: ["(Recommended) ...", "..."], is_multi_select }] })`.
- **Fallback**: If no tool exists, output markdown: `❓ **Q1 - <title>**: ... ➡️ <recommended>`.

Each answer reshapes the tree and unblocks downstream questions. Recompute the frontier and ask the next round. Dependent questions belong to later rounds.

Finding _facts_ is your job, never the user's. Dispatch tools or subagents to inspect code, files, or configs before asking—never ask what you can look up yourself. The _decisions_ are the user's.

The session is done when the frontier is empty: every branch visited, nothing silently assumed. Conclude with a concise specification summary and step-by-step implementation plan. Do not write or edit code until the user confirms.
