# PRD Writer — a Claude skill

Turn an app or feature idea into a complete, **build-ready `PRD.md`** before you write any code.

The PRD it produces is meant to be the single source of truth for the project: good enough that a team, or an AI coding agent, can build from it without anyone explaining it.

## What you get

- A **16-section PRD** written straight to `PRD.md` (or `docs/PRD.md`)
- A one-sentence **objective** about a user action, not a vague business goal
- An evidence-backed **"Why"**. It never invents statistics; gaps are marked `[evidence needed: …]`
- A **database schema** with tables, fields, types, relationships and junction tables, so the front end and back end match
- **Functional requirements** covering every click, loading state and edge case (network loss, permissions, timeouts, limits, empty states, mobile, accessibility)
- **Acceptance criteria** in Given / When / Then format
- **Mermaid diagrams**: user-journey flowchart, ER diagram, plus a sequence or architecture diagram when there's a back end
- **Success metrics** with baseline, target, time frame and guardrails
- **Analytics events** in `object_action` naming
- **Deployment notes** and an ordered **task breakdown** to start building from
- Adjustable depth: a lean version for **solo + AI** builders, a full version for **teams**

## How it works

1. **Reads your context first.** It looks for an existing PRD and your codebase (README, `package.json`, schema files), so it doesn't ask what the code already answers.
2. **Asks only what's missing.** It asks at most 5 questions, all in one message. Say "just go" and it proceeds, listing its assumptions.
3. **Writes the file.** It writes `PRD.md` using the template, not just a chat reply.
4. **Review loop.** It gives you a summary, its assumptions and open questions, then applies all your revision notes in one batch.
5. **Hand-off.** It offers to link the PRD from `CLAUDE.md` and start building from task 1 in plan mode.

## Install

### Claude Code (plugin)

```bash
claude plugin marketplace add loverobusta/prd-skill
claude plugin install prd-writer@loverobusta-prd
```

Or inside a Claude Code session:

```
/plugin marketplace add loverobusta/prd-skill
/plugin install prd-writer@loverobusta-prd
```

Then start a session and ask Claude to plan or spec an app or feature, or run `/prd-writer:prd` followed by your idea.

### Claude Code (skill only, no plugin)

Copy the `skills/prd` folder into `~/.claude/skills/` (for all projects) or `.claude/skills/` (for one project). Then run `/prd`.

### Claude apps (claude.ai / desktop)

1. Download [`dist/prd.zip`](dist/prd.zip).
2. In Claude's settings, open **Skills** and upload the zip.
3. Ask Claude to plan, spec or scope an app or feature.

## Example

```
/prd A booking app for a small yoga studio: members see the weekly
timetable, book or cancel a class, and get a reminder an hour before.
Solo build with an AI co-pilot. Recommend a stack.
```

## Repository layout

```
.claude-plugin/
  plugin.json         # plugin manifest
  marketplace.json    # lets this repo be added as a marketplace
skills/prd/SKILL.md   # the skill itself
dist/prd.zip          # upload-ready package for Claude apps
```

## License

MIT. See [LICENSE](LICENSE).
