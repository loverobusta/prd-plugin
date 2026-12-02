---
name: feature
description: Add a new feature to the project as features/feature-{name}.md, written from a plain-language description and checked against PRD.md and the code. Use when the user runs /feature or asks to add, spec or plan a new feature for an app that has a PRD.
argument-hint: "<describe the feature in plain words>"
---

# /feature

Turn a plain-language feature request into a clear spec file: `features/feature-{name}.md`.

The request is whatever the user wrote after `/feature`. If they wrote nothing, ask in plain text: "What should the feature do? Plain words are fine."

## Steps

1. **Keep the request word for word.** It goes into the file unchanged.
2. **Read the context**: `PRD.md` (or `docs/PRD.md`), `features/README.md`, any related `features/feature-*.md`, and the code this feature would touch (routes, models or schema, screens). Note what already exists, so you don't spec it again.
3. **Ask 1–3 questions, only if a wrong guess would be costly.** Use your multiple-choice question tool (`AskUserQuestion` in Claude Code): one call, 2–4 options each, the recommended option first and marked " (Recommended)", and headers of 12 characters or fewer. For example, header `Notify by` with the options In-app (Recommended) · Email · WhatsApp. If the user says "you decide", choose and mark the choice `[assumed]`.
4. **Name the file**: a short kebab-case slug of the feature, such as `features/feature-google-authenticator.md` or `features/feature-low-stock-alert.md`. If that name exists, ask whether to update it or add a new file with a different name.
5. **Write the file** using the template below.
6. **Update `features/README.md`**: add a row with the feature name, a link to the file, the status (`Proposed`) and today's date. Create the README if it's missing.
7. **Update `PRD.md` where the feature changes it** (schema, flows, events, task breakdown), and add a Changelog row: `<date> · feature-{name} · <one-line summary>`.
8. **Reply** with the file path, a 3-line summary, the size (S / M / L) and any open questions. Then ask (header `Next step`): **Build it now (plan mode)** (Recommended) · **Change the spec** · **Add another feature**.

## Template

```markdown
# Feature: <Name>
_Status: Proposed · Added: <date> · Size: S / M / L_

**Request (verbatim):** "<the user's exact words>"

**What it means:** one or two plain sentences.
**User story:** As a <role>, I want <action> so that <benefit>.

## How it works
1. Step-by-step flow, every click and state (loading, success, error)
2. …

## Edge cases
- Permissions · empty state · failure and retry · limits · offline · mobile · accessibility

## Acceptance criteria
- Given … When … Then …

## Changes
| Area | Change |
|---|---|
| Data / schema | new tables or fields with types, or "none" |
| API / back end | |
| Screens / UI | |
| Analytics | `object_action` events |
| Config | env var names only, never values |

## Out of scope
- …

## Open questions
- …
```

## Rules
- One feature per file. If the request is really two features, say so and offer to make two files.
- Don't contradict the PRD silently. If the feature changes a decision in it, point that out and ask before writing.
- Never write passwords, keys, IPs or other secret values into the file; use env var names only.
