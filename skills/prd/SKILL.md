---
name: "prd"
description: "Write or update a build-ready PRD.md for an app or feature after a few quick questions, and optionally set up a /feature command that writes each new feature to features/feature-{name}.md. Use when the user runs /prd, asks for a PRD, product spec or requirements doc, or asks to plan, spec or scope an app or feature."
---

# PRD Writer

Turn an idea into a complete, build-ready `PRD.md` with as few questions as possible. The PRD must be good enough that a team, or an AI coding agent, can build from it without anyone explaining it.

If the user wrote something after `/prd` (or `/prd-writer:prd`), start from it.

## How to ask

Ask choices with your multiple-choice question tool (`AskUserQuestion` in Claude Code), so the user can pick with the arrow keys and Enter:
- 2–4 options per question, with the recommended option first and " (Recommended)" added to its label.
- Up to 4 questions per call, each with a short header (12 characters or fewer).
- No "Other" option: the tool adds a free-text answer itself.
- Without that tool, use a short numbered list.

Keep it to **one round of questions** where possible, and two at most.

## Step 1: Read what's there
- If `PRD.md` or `docs/PRD.md` exists, summarise it in one line and ask (header `Next step`):
  **Update the PRD** · **Add a feature** (only if `features/` exists: tell them to use `/feature`) · **Start fresh**
- In an existing codebase, skim `README`, `package.json` / `requirements.txt`, config files and any schema files to learn the stack and data model. Don't ask what the code already answers.

## Step 2: Ask a few questions
If the idea isn't described yet, first ask in plain text: "What are you building, and for whom? A few sentences is enough."

Then ask **one call** with only the questions the idea and code don't already answer:

| Header | Question | Options |
|---|---|---|
| `Built by` | Who will build this? | Solo + AI (Recommended) · A team (dev / QA / design) |
| `Tech stack` | Which tech stack? | Recommend one (Recommended) · Use the existing code · I'll specify |
| `MVP` | How big should v1 be? | Smallest useful version (Recommended) · Full feature set |
| `Features` | Track new features later with `/feature`? | Yes, set it up (Recommended) · No |

If the user says "just go", skip the questions and list your assumptions at the top of the PRD.

## Step 3: Write `PRD.md`
- Path: `PRD.md` at the repo root, or `docs/PRD.md` if a `docs/` folder exists. Write it with your file tools. With no file tools, give the whole PRD as one Markdown document.
- Use `references/prd-template.md`. For **solo + AI**, keep sections short and skip staffing and milestones. For **a team**, fill every section.
- For a big PRD, write the outline first, then each section.

### Quality rules
1. **Objective**: one sentence about a user action, not a business number. "Let customers book a generator service in under a minute", not "grow revenue 10%".
2. **Why**: real evidence with links. Never invent statistics. If there's none, write `[evidence needed: …]`.
3. **Database schema**: tables, fields, types and relationships, with junction tables named.
4. **Every feature**: step-by-step behaviour, loading and error states, and edge cases (permissions, network loss, timeouts, limits, empty states, mobile, accessibility).
5. **Acceptance criteria** in Given / When / Then for the key flows.
6. **Metrics**: baseline, target, time frame, plus one guardrail.
7. **Analytics events** named `object_action`.
8. **Mermaid diagrams**: a user-journey `flowchart` and an `erDiagram` at minimum.
9. **MVP tight**, with "Out of scope / later" listed.
10. **Tech stack**: if the user wants a recommendation, compare 2–3 options briefly and pick the simplest one that fits.
11. **Deployment notes**: host, build command, output folder, and env var **names** only (never values).
12. End with **Open Questions** and a **Changelog**.

Before replying, re-read the PRD once to check that features, schema, events and tasks agree with each other, and fix any mismatch.

## Step 4: Set up `/feature` (only if the user said yes)
1. Create `features/README.md` (or `docs/features/README.md` if the PRD is in `docs/`):
   ```markdown
   # Features
   Add a feature with `/feature <describe it in plain words>`.

   | Feature | File | Status | Added |
   |---|---|---|---|
   ```
2. Install the project command by copying this plugin's feature skill into the project: create `.claude/skills/feature/SKILL.md` with the exact contents of `../feature/SKILL.md` (the `feature` skill folder next to this skill's folder). That makes `/feature` available in this project for everyone who opens it in Claude Code.
3. Add one line to `CLAUDE.md` (create it if needed): `Product spec: PRD.md. New features: run /feature, which writes features/feature-{name}.md.`

## Step 5: Reply
Reply with:
- The file path, plus a 5-line summary
- **Assumptions** and **Open questions**
- If `/feature` was set up: "Add features any time with `/feature <your idea>`. Each one becomes `features/feature-{name}.md`." (In a session that's already running, the user may need to restart Claude Code before `/feature` appears. Until then, `/prd-writer:feature` works.)

Then ask (header `Next step`): **Start building (plan mode)** (Recommended) · **Revise the PRD** · **Done for now**.

When the user sends revisions, apply them all in one go, add a Changelog row, and say which sections changed.
