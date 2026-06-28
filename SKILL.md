---
name: local-tool-builder
description: "Build small local tools with Codex from repeated office pain points. Use when asked to create a utility such as an image compressor, converter, batch processor, or lightweight app; Codex should ask product questions, plan first, implement, test with samples, write usage docs, and preserve a reusable process."
---

# Local Tool Builder

Turn a repeated small annoyance into a local utility.

## Workflow
1. Do not start coding immediately. Ask the 5 most important product questions: users, inputs, outputs, success criteria, constraints, and edge cases.
2. Produce a plan with feature list, user flow, technical approach, acceptance criteria, risks, and test samples.
3. Implement the smallest useful version first. Prefer local, inspectable files and a simple UI when the user is non-technical.
4. For image tools, test file size, dimensions, format conversion, text readability, QR code usability, and output naming.
5. Never overwrite originals by default. Use an output folder and clear before/after comparison.
6. Write a short usage guide and troubleshooting notes.
7. Save the build pattern to `AGENTS.md` or a project skill for future tools.
