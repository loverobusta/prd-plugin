# Self-assessment

There are two loops: one checks the **document** you just wrote, the other checks **this skill**.

## 1. PRD health check (after every PRD write or major update)

Score the PRD against each check: ✅ pass · ⚠️ partial · ❌ missing.

| # | Check | Passes when |
|---|---|---|
| 1 | Objective | One sentence about a user action, not a business number |
| 2 | Evidence | The "Why" has real sources or explicit `[evidence needed]` markers, and nothing invented |
| 3 | Users & roles | Every role has permissions, and user stories exist |
| 4 | MVP cut | "In v1" and "Out of scope / later" are both explicit |
| 5 | Schema | Every entity the features mention exists, with fields, types, relations and junction tables |
| 6 | Flows | Every feature has step-by-step behaviour, including loading, success and error states |
| 7 | Edge cases | Network, permissions, timeouts, limits, empty states, mobile, accessibility are each covered or marked N/A |
| 8 | Acceptance criteria | Given/When/Then for every key flow |
| 9 | Metrics | Baseline, target, time frame, plus at least one guardrail |
| 10 | Analytics | One `object_action` event per journey step |
| 11 | Diagrams | A flowchart and an erDiagram at minimum; a sequence diagram when there's a back end |
| 12 | Deployment | Host, build command, output dir and env var names are given, with no secret values |
| 13 | Secrets | No real IPs, hosts, passwords or keys anywhere (run `vault.py scan PRD.md` if available) |
| 14 | Consistency | Features, schema, analytics and tasks agree with each other and with `product/*.md` |
| 15 | Buildability | An agent could start task 1 without asking anything |

Reply with:
- **Score**: `n/15 ✅`
- **Top 3 gaps**, each with the exact section and a one-line fix
- Then ask with options, under the header `Fix gaps`: **Fix all now (Recommended)** · **Pick which to fix** · **Leave as is**.

Fix ❌ items in **Secrets** (13) and **Consistency** (14) right away without asking. A leaked credential or a contradictory spec is never optional.

## 2. Skill retrospective (improving this skill)

While working, notice moments where **this skill's own instructions fell short**:
- The user had to correct something the skill should have caught
- You asked a question the skill should have told you to ask (or one it told you to ask that wasn't needed)
- The template lacked a section the project clearly needed (for example i18n, payments, offline sync, compliance, AI/LLM features, multi-tenancy)
- A rule produced a worse result in this case
- The user repeated the same instruction twice

When one happens, append it to `.prd/skill-feedback.md` (create it if needed). Never include secrets.

```markdown
- <date> · <mode: discovery | prd | feature | guard> · <what happened> → <suggested change to the skill>
```

At the end of a PRD or feature session, if anything was logged this session, add a short section to your reply:

> **Skill improvement ideas** (logged to `.prd/skill-feedback.md`)
> - …

Don't edit the skill's own files on your own. Suggestions only.

## 3. `/prd review-skill` (on request)

When the user asks to review, upgrade or improve the skill itself:

1. Read this skill's `SKILL.md` and every file in `references/` (they're in this skill's directory), plus `.prd/skill-feedback.md` if it exists.
2. Assess the skill against:
   - The feedback log: which items recur?
   - Coverage gaps: product types the template handles badly (mobile apps, APIs, AI features, marketplaces, B2B SaaS, internal tools, games)
   - Clarity: contradictions between files, vague rules, rules nobody can check
   - Length: anything that could move from `SKILL.md` into a reference file
   - Safety: any path where a secret could still slip through
3. Reply with a prioritised list (High / Medium / Low). For each item give the problem, the evidence, and the **exact proposed edit** (a before/after or a diff of the file and section).
4. Ask which edits to apply, as a multi-select question (one option per edit, up to 4 per question). If the user has a clone of the skill's repository open (for example `prd-plugin/`), apply the approved edits there, bump `version` in `.claude-plugin/plugin.json`, and add an entry to `CHANGELOG.md`. Otherwise, give the edits as a ready-to-paste block, or as a GitHub issue text for `loverobusta/prd-plugin`.
