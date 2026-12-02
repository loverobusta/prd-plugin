---
name: "prd"
description: "Plan an app or feature before building: step-by-step discovery docs (goal, audience, context, do/don't rules), a build-ready PRD.md, plain-language feature requests turned into features.md, model routing (Opus for research, Sonnet for building, Haiku for quick questions), and a secrets guard that keeps real IPs, DB endpoints and .env values hidden behind placeholders. Use when the user runs /prd, asks for a PRD, product spec, requirements doc or feature spec, wants to plan, scope or spec an app or feature, or asks to review or improve this skill."
---

# PRD Writer

Turn an idea into product docs that a team, or an AI coding agent, can build from without anyone explaining them. The docs are the single source of truth for the project.

If the user typed something after the command (`/prd`, or `/prd-writer:prd` as a plugin) or described the idea in their message, start from it.

## Asking the user: always as selectable options

Whenever the user has to pick between options, use your **multiple-choice question tool**: `AskUserQuestion` in Claude Code, or the equivalent in other apps. The user then moves through the options with the arrow keys and presses Enter to choose, instead of typing a number. Never write the options as a numbered list in chat when that tool is available.

- **Per question:** 2–4 options. The label is 1–5 words, and the description is one short line saying what happens. Put the recommended option first and add " (Recommended)" to its label. Don't add an "Other" option, because the tool adds a free-text answer automatically.
- **Per call:** up to 4 questions. Each has a short header chip of 12 characters or fewer, such as `Next step`, `Models`, `Audience` or `Notify by`.
- **Context first:** before the question, write one or two lines of context. For example: "There's already a PRD.md here: *Grazy Admin: Customer Enquiry Management* (draft, team, all 16 sections, 3 `[evidence needed]` gaps; backend and frontend are built)."
- **Other questions:** open questions with no sensible options, such as "Describe the idea in your own words", are asked as plain text.
- **Without the tool** (for example in some chat apps, or in an unattended run), fall back to a short numbered list.

### Standard menus

**Existing PRD found:** header `Next step`

| Label | Description |
|---|---|
| Add a new feature | Describe it in plain words, and I'll spec it in product/features.md (usual for a built app) |
| Update the PRD | Send changes, or I'll fill gaps such as evidence and open questions |
| Health check | Score the PRD and list its top gaps |
| Start fresh | Replace it with a new PRD |

When the app is already built, put **Add a new feature** first and mark it (Recommended). When it isn't built yet, put **Update the PRD** first.

**No PRD yet:** header `How to start`. Options: **Step by step (Recommended)**, meaning goal → audience → context → rules → PRD; and **PRD straight away**, meaning the PRD is written now and anything missing is asked in one go.

**Model routing:** see `references/models.md` §1. That's four questions in one call, with the headers `Research`, `Build`, `Quick Qs` and `Mode`.

## Step 0: Model routing (always first)

Before anything else in a session, including the discovery-or-PRD question and before reading code:

- **Claude Code, `.prd/config.json` has no `"models"` key:** ask the model questions from `references/models.md` §1 first (research model, build model, quick-question model, auto or suggest mode) in **one** message, save the answers, then continue.
- **Claude Code, models already saved:** start your first reply with one line: `Models: research Opus · build Sonnet · quick Haiku (auto). Say "change models" to change.` (using the saved values). Then continue.
- **Claude apps** (no model switching there): start with one line recommending the model for this session. For example: "Tip: pick Opus in the model menu for discovery and PRD drafting; Haiku is enough for quick questions later." Don't ask a question.

If the user answers "default" or skips, use Opus / Sonnet / Haiku in auto mode.

## Pick the mode

| The user… | Mode | Read |
|---|---|---|
| has a fuzzy idea, says "start from scratch", or there's no `product/` folder and no PRD | **Discovery**, then **PRD** | `references/discovery.md` |
| has a clear idea, or the discovery files exist | **PRD** | the workflow below and `references/prd-template.md` |
| already has a built app or MVP and asks for something new in plain words | **Feature** | `references/features.md` |
| says `/prd review`, or asks "is my PRD good / complete?" | **Health check** | `references/self-review.md` §1 |
| says `/prd review-skill`, or asks to upgrade or improve this skill | **Skill review** | `references/self-review.md` §3 |
| mentions servers, IPs, databases, domains, `.env`, keys or passwords | **Secrets guard**: always on, in every mode | `references/secrets-guard.md` |
| says `/prd models` or "change models" | **Model routing** setup (also Step 0 of every session) | `references/models.md` |

If it's unclear whether the user wants discovery or a direct PRD, ask once with the **No PRD yet** menu above.

## Secrets guard (always on)

Real credentials never appear in anything you write or say. The agent works with placeholders like `{{SERVER_IP}}` and `{{DB_HOST}}`, and the user's real values live in `.prd/vault.json` on their computer. `scripts/vault.py` (in this skill's directory) swaps the real values in when a command runs and masks them in the output. Read `references/secrets-guard.md` the first time anything credential-like comes up, and before any command that touches a server, database or `.env` file.

## Model routing (always on)

Use the right model for the job: **research and heavy work → Opus**, **building → Sonnet**, **quick questions → Haiku**, unless the user chose differently. Step 0 above runs at the start of every session; read `references/models.md` for the details. It covers asking the user once and saving the choice in `.prd/config.json`, classifying each request, handing work to the `prd-researcher`, `prd-builder` and `prd-quick` helpers on those models, and suggesting a model switch where a helper can't be used (including in Claude apps).

## PRD workflow

### Step 1: Read the context first
- Read `product/*.md` if it exists: `goal.md`, `audience.md`, `context.md`, `instructions.md`. Never break a rule in `instructions.md`.
- Look for an existing `PRD.md` or `docs/PRD.md`. If one exists, summarise it in a line or two and show the **Existing PRD found** menu above.
- In an existing codebase, check `README`, `package.json`, `requirements.txt`, the framework config files and any database/schema files. Infer the real tech stack and data model; don't ask about things the code already answers.
- With no codebase (a new idea, or a chat app without a project), skip the code checks.

### Step 2: Collect the inputs (ask only what's missing)
You need these six inputs:
1. **What we're building**: one paragraph, plus the look and feel (style, colours, fonts).
2. **Users and roles**: for example visitor / employer / admin.
3. **MVP scope**: what's in v1 and what waits until later.
4. **Tech stack**: framework, back end/database, styling, hosting. Or "recommend one".
5. **Features**: a bullet list.
6. **Audience**: a solo builder working with an AI co-pilot, or a team (Dev / QA / Design). This sets the depth.

Ask all missing questions in **one go**, as selectable options with likely answers: up to 4 per call, and at most 2 calls. Combine related inputs when needed. If the user says "just go", proceed and list your assumptions at the top of your reply.

### Step 3: Write the PRD to the file
- Default path: `PRD.md` at the repo root, or `docs/PRD.md` if a `docs/` folder already exists.
- **Write it with your file tools.** Don't only print it in chat. With no file tools (for example a chat app), deliver the whole PRD as one Markdown document the user can save as `PRD.md`.
- Use `references/prd-template.md`. For a **solo + AI** build, skip team milestones and staffing, and don't write it like a corporate document. For a **team** build, keep every section in full detail.
- For a big PRD, write the outline first, then fill each section.

### Step 4: Health check and review loop
Run the health check in `references/self-review.md` §1 on what you wrote, and fix anything about secrets or consistency straight away. Then reply with:
- The file path
- A 5-line summary
- The health score and the top 3 gaps
- **Assumptions** you made
- **Open questions** for the user

Ask the user to send all their revision notes **in one batch**. Apply them, add a Changelog row, and confirm which sections changed. If the user asks what something means (for example a junction table), explain it simply, then offer to refine the PRD.

### Step 5: Hand-off to building
Offer to:
- Add to `CLAUDE.md`: `Product spec: see PRD.md (source of truth for features and the data model). Rules: product/instructions.md. New feature requests go in product/features.md.`
- Start building in **plan mode** from task 1 of the Task Breakdown.
- For an MVP without a back end, use **mock data shaped exactly like the database schema**, so connecting the real database later is easy.
- After the build, handle new requests in **Feature** mode.

## Quality rules (always follow)

1. **The objective is one sentence about a user action**, not a business result.
   - Weak: "Increase revenue by 10%."
   - Good: "Let users reorder a past order in one tap, so repeat ordering takes seconds."
2. **The "Why" needs real evidence**: user feedback, data, competitor examples or studies, with links. **Never invent statistics or studies.** If there's no evidence, write `[evidence needed: …]`.
3. **Always include the database schema**: tables, fields, types and relationships, with junction tables named for many-to-many relationships.
4. **Functional requirements list every step and click**, including timings, loading states and **edge cases**: network loss and reconnecting, permissions, timeouts and failures (and what the user sees), limits, empty states, mobile vs desktop, accessibility.
5. **Acceptance criteria** in Given / When / Then format for the key flows.
6. **Metrics are ones this feature directly moves**, each with a baseline, target and time frame, plus guardrail metrics.
7. **Analytics events** use `object_action` snake_case names with properties, one per step of the user journey.
8. **Mermaid diagrams**: at least a user-journey `flowchart` and an `erDiagram`. Add a `sequenceDiagram` or architecture diagram when there's a back end.
9. **Keep the MVP tight**, and list "Out of scope / later" explicitly.
10. **The tech stack is a preference.** If none is chosen, recommend one with a short comparison of 2–3 options. Prefer the simplest option that meets the needs.
11. **Deployment notes**: host, build command, output directory, base directory, and env var **names** only. Write servers and endpoints as `{{PLACEHOLDERS}}`.
12. **End with Open Questions and a Changelog.**

## Improving this skill

While you work, note where this skill's instructions fell short, and log it to `.prd/skill-feedback.md` as described in `references/self-review.md` §2. At the end of a session, list any **Skill improvement ideas**. Never edit the skill's own files without the user's approval.

## Prompting notes for yourself
- Be explicit about file actions: create, update or replace a section. Confirm what changed.
- Plan thoroughly up front (schema, scaffolding, diagrams, tasks), so the coding phase doesn't have to make those decisions again.
- Keep every doc current as decisions change. They're living documents.
