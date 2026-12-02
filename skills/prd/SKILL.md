---
name: "prd"
description: "Write or update a Product Requirements Document (PRD.md) for an app or feature before building. Use when the user runs /prd, asks for a PRD, product spec or requirements doc, or asks to plan, spec or scope an app or feature."
---

# PRD Writer

Turn an app or feature idea into a complete, build-ready `PRD.md`. The PRD must be good enough that a team, or an AI coding agent, can build from it without anyone explaining it. It is the single source of truth for the project.

If the user typed a description after the command (`/prd`, or `/prd-writer:prd` when installed as a plugin) or described the idea in their message, start from it.

## Workflow

### Step 1 — Read the context first
- Look for an existing `PRD.md` or `docs/PRD.md`. If one exists, ask whether to **update** it or **start fresh**.
- If you're in an existing codebase, check `README`, `package.json`, `requirements.txt`, the framework config files and any database/schema files. Infer the real tech stack and data model from them; don't ask about things the code already answers.
- If there's no codebase yet (a new idea, or you're in a chat app without a project), skip this step.

### Step 2 — Collect the inputs (ask only what's missing)
You need these six inputs:
1. **What we're building**: one paragraph, plus the look and feel (style, colours, fonts).
2. **Users and roles**: for example visitor / employer / admin.
3. **MVP scope**: what's in v1 and what waits until later.
4. **Tech stack**: framework, back end/database, styling, hosting. Or "recommend one".
5. **Features**: a bullet list.
6. **Audience**: a solo builder working with an AI co-pilot, or a team (Dev / QA / Design). This sets the depth.

Ask all missing questions in **one message, 5 questions at most** (combine related inputs into one question when needed). If the user says "just go", proceed and list your assumptions at the top of your reply.

### Step 3 — Write the PRD to the file
- Default path: `PRD.md` at the repo root, or `docs/PRD.md` if a `docs/` folder already exists.
- **Write it to the file with your file tools.** Don't only print it in chat.
- If you have no file tools (for example in a chat app), deliver the whole PRD as a single Markdown document the user can download or copy as `PRD.md`, then follow the same review loop.
- Use the section template below. For a **solo + AI** build, skip team milestones, staffing and hiring plans; don't write it like a formal corporate document. For a **team** build, keep every section, with full detail.
- For a big PRD, write the outline first, then fill each section.

### Step 4 — Review loop
Reply with:
- The file path
- A 5-line summary
- **Assumptions** you made
- **Open questions** for the user

Then ask the user to send all their revision notes **in one batch**. Apply them to the file and confirm which sections changed. If the user asks what something in the PRD means (for example a junction table), explain it simply, then offer to refine the PRD.

### Step 5 — Hand-off to building
Offer to:
- Add one line to `CLAUDE.md`: `Product spec: see PRD.md. Follow it as the source of truth for features and the data model.`
- Start building in **plan mode** from task 1 of the Task Breakdown.
- For an MVP without a back end, use **mock data shaped exactly like the database schema**, so connecting the real database later is easy.

## Quality rules (always follow)

1. **The objective is one sentence about a user action**, not a business result.
   - Weak: "Increase revenue by 10%."
   - Good: "Let users reorder a past order in one tap, so repeat ordering takes seconds."
   - Revenue is a by-product of the user action.
2. **The "Why" needs real evidence.** Use user feedback, data, competitor examples or studies, with links. **Never invent statistics or studies.** If no evidence is available, write `[evidence needed: …]`.
3. **Always include the database schema**: tables, fields, types, relationships. Name junction tables for many-to-many relationships. Without a schema, the AI guesses the front end and the back end won't match.
4. **Functional requirements list every step and click**, including timings, loading states, and **edge cases**:
   - Network loss or reconnecting
   - Permissions (who is allowed to do this)
   - Timeouts and failures, and what the user sees
   - Limits (sizes, counts)
   - Empty states
   - Mobile vs desktop
   - Accessibility
5. **Add acceptance criteria** in Given / When / Then format for the key flows.
6. **Metrics are ones this feature directly moves.** Don't use revenue unless it's a revenue feature. For each metric, give the baseline, the target and the time frame. Add guardrail metrics (things that must not get worse).
7. **Analytics events** use `object_action` snake_case names with properties, one per step of the user journey.
8. **Mermaid diagrams**: at least the main user journey (`flowchart`) and the data model (`erDiagram`). Add a `sequenceDiagram` or architecture diagram when there's a back end.
9. **Keep the MVP tight**: only the public-facing core first. List "Out of scope / later" explicitly.
10. **The tech stack is a preference.** If the user hasn't chosen one, recommend one with a short comparison of 2–3 options and why. Prefer the simplest option that meets the needs (for example, React + Vite for a simple single-page app; a server-rendered/SSG framework when SEO matters).
11. **Write deployment notes**: host, build command, publish/output directory, base directory (if the app isn't at the repo root), and the environment variables needed (names only, never secret values).
12. **End with Open Questions** for anything unresolved, so the team (or the user) can answer them before building.

## PRD template

```markdown
# PRD: <Product / Feature name>
_Last updated: <date> · Status: Draft_

## 1. Objective
One sentence: build <feature> for <user> so they can <action>, leading to <user outcome>.

## 2. Why (problem & evidence)
- The problem today, who feels it, and the evidence (with links)
- Value to the user; value to the business (as a by-product)

## 3. Users & Roles
| Role | Can do | In MVP? |
Personas / ICP (short). User stories: "As a <role>, I want <action> so that <benefit>."

## 4. MVP Scope
**In v1:** …
**Out of scope / later:** …

## 5. High-Level Solution
3–6 big steps of the main flow, plus the Mermaid user-journey flowchart.

## 6. Features & Functional Requirements
For each feature:
- Step-by-step behaviour (every click, state, timing)
- Edge cases & error states
- Acceptance criteria (Given / When / Then)

## 7. Design & UX
Visual style (colours, fonts, tone), key screens, links to mock-ups if any.

## 8. Tech Stack
| Layer | Choice | Why |
framework · back end/DB · auth · styling · hosting

## 9. Data Model / Database Schema
Tables, fields, types, relationships (incl. junction tables), plus a Mermaid erDiagram.

## 10. Architecture & Data Flow
Mermaid diagram(s): how front end, back end and third-party services connect.

## 11. Non-Functional Requirements
Performance / page speed, security & privacy, accessibility, SEO (sitemap, robots, meta, schema markup) if relevant.

## 12. Analytics Events
| Event | Fired when | Properties |

## 13. Success Metrics
| Metric | Type (primary / secondary / guardrail) | Baseline | Target | Time frame |

## 14. Integrations & Deployment
Third-party services, host, build command, output dir, base dir, env var names, backups.

## 15. Task Breakdown
Ordered, small build steps (each one testable), starting with the MVP.

## 16. Open Questions
| Question | Asked by | Answer | Status |
```

## Prompting notes for yourself
- Be explicit about file actions: create, update or replace a section in `PRD.md`. Confirm what changed.
- Plan thoroughly up front (schema, scaffolding, diagrams, tasks), so the coding phase doesn't have to make those decisions again.
- Keep the PRD updated as decisions change. It's a living document.