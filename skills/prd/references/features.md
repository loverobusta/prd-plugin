# Feature requests after the build

Use this when the app already exists (or the MVP is built) and the user asks for something new in plain words, for example "customers should be able to pay later", "add a thing so I get a message when stock is low", or "make the login easier".

The output is a new entry in `product/features.md` (create the file if needed; use `docs/features.md` if the project keeps docs there), plus updates to `PRD.md` where the feature changes it.

## Steps

1. **Capture the request word for word.** Never rewrite the user's sentence. Their phrasing is the source of truth for intent.
2. **Ground it in reality.** Read `PRD.md`, `product/*.md` (especially `instructions.md` for "never do" rules) and the relevant code: routes, models or schema, the components the feature touches. Work out what already exists, so you don't spec what's already there.
3. **Translate it into product terms.** Work out who wants this, what they do step by step, and what changes in data, screens and permissions.
4. **Ask 1–3 clarifying questions in one call, as selectable options** (`AskUserQuestion` in Claude Code), only where a wrong guess would be expensive. For example, header `Notify by` with the options Email, WhatsApp and In-app banner. If the user says "you decide", choose and mark it `[assumed]`.
5. **Write the entry** using the template below. Number entries `F-001`, `F-002`, …, newest at the top of the list, below the index table.
6. **Sync the PRD.** Update the sections the feature changes (schema, flows, analytics events, metrics, task breakdown) and add a line to the PRD changelog: `<date> · F-00X · <one-line summary>`.
7. **Check conflicts.** If the feature breaks a rule in `instructions.md` or a non-goal in `goal.md`, say so plainly and ask before writing it as "planned".
8. **Reply** with the feature ID, a 3-line summary, the size estimate and the open questions. Then ask with options, under the header `Next step`: **Build it now (plan mode)** · **Refine the spec** · **Add another feature**.

## Entry template

```markdown
## F-00X: <Short feature name>
_Status: Proposed · Requested: <date> · Size: S / M / L_

**Request (verbatim):** "<the user's exact words>"

**What it means:** One or two plain sentences.
**User story:** As a <role>, I want <action> so that <benefit>.
**Why now:** <the pain or evidence the user gave, or `[evidence needed]`>

### Behaviour
1. Step-by-step flow, every click and state, including loading and success
2. …

### Edge cases
- Permissions · empty state · failure and retry · limits · offline · mobile · accessibility

### Acceptance criteria
- Given … When … Then …

### Changes
| Area | Change |
|---|---|
| Data / schema | new table or field, with types (or "none") |
| API / back end | |
| UI | screens or components |
| Analytics | `object_action` events |
| Config / secrets | env var **names** or `{{PLACEHOLDER}}` only |

### Out of scope
- …

### Open questions
- …
```

## Index table (top of features.md)

```markdown
# Features
| ID | Feature | Status | Size | PRD sections touched |
|---|---|---|---|---|
```

Keep the index current. Statuses are: Proposed → Approved → In progress → Shipped, or Dropped (with the reason).
