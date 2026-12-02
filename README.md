# PRD Writer: a Claude Code plugin

Answer a few quick questions and get a **build-ready `PRD.md`**. Then add features any time with **`/feature`**, and each one gets its own file.

## How it works

```
/prd a service-booking app for my generator business
```

1. **A few questions** appear as options you pick with ↑/↓ and Enter: who builds it, the tech stack, MVP size, and whether to track features.
2. **`PRD.md` is written**: objective, users and roles, MVP scope, features with every step and edge case, acceptance criteria, database schema, Mermaid diagrams, metrics, analytics events, deployment notes, a task breakdown and open questions.
3. **If you chose to track features**, setup adds a `/feature` command to your project, once.

From then on:

```
/feature customers should get a WhatsApp message when their service is due
```

This creates **`features/feature-service-due-reminder.md`**:
- your request, word for word
- what it means, as a user story
- the step-by-step flow and edge cases
- acceptance criteria
- data, API and screen changes
- open questions

It also adds a row to `features/README.md` and updates `PRD.md` where the feature changes it.

## Install

```bash
claude plugin marketplace add loverobusta/prd-plugin
claude plugin install prd-writer@loverobusta-prd
```

Start a new Claude Code session, then run `/prd-writer:prd`, or just ask Claude to plan or spec something. After setup, `/feature` works in your project. Until you restart Claude Code, `/prd-writer:feature` does the same.

To update:

```bash
claude plugin marketplace update loverobusta-prd
claude plugin update prd-writer@loverobusta-prd
```

### Claude apps (claude.ai / desktop)

Download [`dist/prd.zip`](dist/prd.zip) (and [`dist/feature.zip`](dist/feature.zip) if you want feature specs), then upload them in Claude's settings under **Skills**.

## What you get in your project

```
PRD.md                          the spec: single source of truth
features/
  README.md                     list of features with status
  feature-<name>.md             one file per feature
.claude/skills/feature/         the /feature command (added by setup)
```

## Looking for the secrets guard or model routing?

They moved to a separate plugin: [loverobusta/gatekeeper-plugin](https://github.com/loverobusta/gatekeeper-plugin).

## Repository layout

```
.claude-plugin/       plugin and marketplace manifests
skills/prd/           /prd: questions → PRD.md (template in references/)
skills/feature/       /feature: plain words → features/feature-<name>.md
dist/                 upload-ready zips for Claude apps
```

## License

MIT. See [LICENSE](LICENSE).
