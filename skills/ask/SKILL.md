---
name: ask
description: Quick question about the project's PRD, product docs or code, answered fast on a small model. Run as /prd-writer:ask <question>.
argument-hint: "<quick question>"
model: haiku
disable-model-invocation: true
---

Answer this quick question about the project: $ARGUMENTS

- Look in `PRD.md`, `product/*.md` and `product/features.md` first, then the code if needed.
- Answer in a few sentences, plus the file and section the answer comes from. Explain technical terms simply, with a tiny example.
- Don't edit files. If the question really needs research, planning or code changes, say so in one line and suggest `/prd-writer:research` or the build helper.
- Never read `.env`, `.prd/vault.json` or `*.revealed.*` files, and never repeat a credential. Use `{{PLACEHOLDER}}` names.
