---
name: research
description: Deep research or heavy reasoning for product planning (competitors, evidence for the PRD, architecture, data model), run on a large model in a separate helper. Run as /prd-writer:research <topic>.
argument-hint: "<research topic or hard question>"
model: opus
context: fork
agent: prd-researcher
disable-model-invocation: true
---

Research this for the project and report back: $ARGUMENTS

1. Read `PRD.md` and `product/*.md` first, so the research fits the product, its audience and the "Never do" rules.
2. Search widely and use primary sources. Every claim needs a link. Never invent numbers; mark gaps `[evidence needed: …]`.
3. Return:
   - **Answer**: 3–5 lines
   - **Findings**: bullets with sources
   - **What this means for the PRD**: exact sections to add or change
   - **Open questions**
4. Use `{{PLACEHOLDER}}` names for any credentials, and never read secret files.
