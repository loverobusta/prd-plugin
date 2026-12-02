# Discovery: from a vague goal to clear product docs

Use this before writing a PRD when the idea is still fuzzy, the user asks to "start from scratch", or `product/` doesn't exist yet. The output is a small set of files the PRD (and any coding agent) builds on:

```
product/
  vague-goal.md     the idea in the user's own words, untouched
  goal.md           the sharpened goal: outcome, success, non-goals
  audience.md       who it's for, their problems, roles
  context.md        the world around it: business, market, constraints, existing assets
  instructions.md   how to work: must do, must NOT do, style, tech rules
```

If the project already has these files, read them first and only fill gaps.

## How to run it

**One step at a time.** Each step is one question call from you with **2–4 questions**. Write that step's file, show a 3-line summary, ask "Good, or anything to change?", then move to the next step. Never dump all the questions at once.

For every question:
- Offer **2–4 likely answers** based on what you know so far, as **selectable options** (`AskUserQuestion` in Claude Code; see "Asking the user" in `SKILL.md`). The user picks one with the arrow keys and Enter, or types their own answer. Ask open questions, such as "describe the idea in your own words", as plain text.
- Accept "skip" or "you decide". Then write your best guess marked `[assumed]` so it is easy to find and correct later.
- Keep the user's words. Don't polish their meaning away.

If the user says "just go" at any point, fill the remaining files with clearly marked `[assumed]` content and continue to the PRD.

## Step 0: vague-goal.md

Ask: "Tell me the idea in your own words, however rough. What do you want to exist that doesn't today?"

Write their answer **verbatim** under `## In their words`, then add:
- `## What I heard`: 3 bullet points restating it
- `## Unclear so far`: the open points you'll resolve in the next steps

## Step 1: goal.md

Ask about:
- The **one outcome** that makes this worthwhile (a user doing something, not "make money")
- How they'll know it worked (a rough number or a moment: "50 bookings a week", "I stop using WhatsApp for orders")
- Deadline or rough timeline
- What this is **not** (non-goals)

Sections: `Objective (one sentence)`, `Success looks like`, `Timeline`, `Non-goals`.

## Step 2: audience.md

Ask about:
- Who uses it: primary user, other roles (admin, staff, customer)
- Their main pain today and what they currently use instead
- Where and how they'll use it: phone or desktop, language, tech comfort, accessibility needs
- Who pays or decides, if different from who uses it

Sections: `Primary users`, `Other roles` (table: Role · Can do · Needs), `Pains & current workaround`, `Usage context`, `Buyer / decision maker`.

## Step 3: context.md

Ask about:
- The business or project around it, in a sentence or two
- Competitors or tools people use now, and links to anything they like or dislike
- Constraints: budget, team size (solo + AI, or a team), hosting or tools already paid for, legal or compliance needs, data they already have
- Existing assets: domain, brand colours and fonts, designs, an existing codebase or database

Sections: `Business`, `Market & alternatives`, `Constraints`, `Existing assets`, `Environments`. Under environments, list servers, databases and domains by **placeholder only** (`{{SERVER_IP}}`, `{{DB_HOST}}`). Follow `references/secrets-guard.md`: if the user offers real values, ask them to store them with `vault.py set` instead.

## Step 4: instructions.md (what to do and what NOT to do)

Ask about:
- **Hard "don'ts"**: things the agent must never do. For example: never change the database schema without asking, never add paid services, never touch the `payments/` folder, never send emails to real customers, no dark patterns.
- **Must-dos**: for example mobile-first, Hindi + English, tests for every feature, use an existing component library
- **Style**: tone of voice for copy, visual style, code style or framework rules
- **How to work with the user**: ask before big changes? how often to check in? who approves?

Sections: `Never do`, `Always do`, `Style`, `Working agreement`, `Secrets` (always include: "Credentials are placeholders only. See `.prd/` vault rules.").

`instructions.md` is the agent's rulebook. Offer to add this line to `CLAUDE.md`:
`Follow product/instructions.md (rules) and product/goal.md (objective) for all work in this repo.`

## After discovery

1. Show the five files as a short checklist with one line each.
2. Ask any remaining **must-have** PRD inputs that discovery didn't cover (tech stack, MVP cut), at most 3 questions.
3. Write the PRD. At its top, link the source files: `Built from: product/goal.md · audience.md · context.md · instructions.md`. Don't copy them wholesale. Summarise and link.
4. When a later answer changes an earlier file, update that file too and say which one changed.
