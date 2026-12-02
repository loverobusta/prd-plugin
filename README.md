# PRD Writer: a Claude skill

Plan an app or feature properly **before** you build it, and keep your credentials out of the AI's hands while you do.

PRD Writer takes you from a vague idea to build-ready product docs, step by step. It turns plain-language feature requests into proper specs after launch, checks its own work, and suggests improvements to itself. Its **secrets guard** means the AI only ever sees placeholders like `{{SERVER_IP}}`, never your real server IPs, database endpoints or `.env` values.

## What it does

Every choice appears as **selectable options** in Claude Code: move with ↑/↓, press Enter, or type your own answer.

| Mode | You say | You get |
|---|---|---|
| **Discovery** | "I want to build something for my generator business… not sure exactly" | Guided questions, one step at a time, producing `product/vague-goal.md`, `goal.md`, `audience.md`, `context.md` and `instructions.md` (including what the agent must **never** do) |
| **PRD** | `/prd a booking app for a yoga studio` | A complete 17-section `PRD.md`: schema, flows, edge cases, acceptance criteria, metrics, analytics, Mermaid diagrams, deployment notes, task breakdown |
| **Feature** | "customers should be able to pay later" (after the app is built) | A structured entry in `product/features.md` (your words kept verbatim, then user story, flow, edge cases, acceptance criteria, schema changes) with the PRD updated to match |
| **Health check** | `/prd review` | A 15-point score of your PRD, the top 3 gaps and an offer to fix them |
| **Skill review** | `/prd review-skill` | The skill audits itself against what went wrong in past sessions and proposes exact edits to its own instructions |
| **Model routing** | Always on | Research and heavy work go to **Opus**, building to **Sonnet**, quick questions to **Haiku**. You choose once per project. Details below. |
| **Secrets guard** | Always on | Credentials are blocked, stored locally and replaced with placeholders. Details below. |

## Model routing

**At the start of a PRD session** (step 0, before any other question), the skill asks which model to use for each kind of work and saves your answer in `.prd/config.json`. In later sessions it just shows your saved choice in one line:

| Kind of work | Examples | Default |
|---|---|---|
| Research / heavy | competitor research, evidence for the PRD, full PRD drafts, architecture, `/prd review-skill` | **Opus** |
| Execute / build | coding tasks from the PRD, running tests, wiring the database | **Sonnet** |
| Quick question | "what's a junction table?", "is F-003 shipped?" | **Haiku** |

- **Auto mode** (default, Claude Code plugin): each task goes to a helper running on your chosen model: `prd-researcher`, `prd-builder` or `prd-quick`. Your main session doesn't need to switch.
- **Suggest mode**: everything stays in your session, and the skill suggests `/model opus` or `/model sonnet` when a big task doesn't fit your current model.
- **Shortcuts**: `/prd-writer:ask <question>` answers fast on Haiku; `/prd-writer:research <topic>` does deep research on Opus and returns sources.
- **Claude apps**: models can't be switched automatically there, so the skill suggests which model to pick for big tasks.

Run `/prd models` (or say "change models") to change your choice.

## Secrets guard

You type a message with a real credential:

```
deploy the app to 78.23.42.3 and connect to postgres://admin:S3cret@mydb.xyz.rds.amazonaws.com/app
```

In Claude Code with the plugin installed, the message is **stopped before Claude sees it**:

```
Secrets guard: your message was NOT sent to Claude because it contains credentials.
They are now saved only on this computer, in .prd/vault.json:
  - database url -> {{DATABASE_URL}}
  - server ip -> {{SERVER_IP}}
Send your message again using the placeholders above…
```

### Choose what happens: guard off, auto placeholders, or manual placeholders

When a message contains credentials, a small pop-up asks what to do (macOS, or Linux with `zenity`):

| Option | What happens |
|---|---|
| **Use placeholders and send automatically (remember my choice)** *(default)* | The message is rewritten (`78.23.42.3` → `{{SERVER_IP}}`) and **sent for you**. You aren't asked again in this project. |
| **Use placeholders and send automatically (this time only)** | The same, but you're asked again next time. |
| **Send with real values (this message only, for testing)** | The message goes to Claude unchanged. |
| **Turn guard off for this project (testing)** | No checks until you turn it back on. Each message that contains credentials shows a reminder that the guard is off. |
| **I'll rewrite it myself** | You retype the message using the names shown. Cancel does the same. |

**How auto-send works:** Claude Code hooks can block a message but can't change it. So the guard blocks the original, puts the placeholder version on your clipboard, and on macOS pastes it and presses Enter in the same terminal window. The first time, macOS asks you to allow your terminal app (Terminal, iTerm, VS Code…) under **System Settings → Privacy & Security → Accessibility**. If that's not allowed, or you've switched to another app, nothing is typed; just press Cmd+V and Enter yourself. On Linux and Windows, the message is copied for you to paste. To switch auto-send off, set `"auto_send": false` in `.prd/config.json`.

When a message is stopped but not sent automatically, the guard tells you why. To check your setup (pop-up, clipboard, macOS permissions, recent guard events), run:

```bash
python3 .prd/vault.py doctor
```

When there's no pop-up (Windows, SSH, or a desktop that can't show it), the message is blocked, and the rewritten message is shown for you to copy. You switch modes by starting a message with a tag:

| Tag at the start of a message | Effect |
|---|---|
| `#guard-off` | Send this one message with real values |
| `#guard-off-project` | Guard off for this project (testing) |
| `#guard-on` | Guard on, asks each time (default) |
| `#guard-auto` / `#guard-manual` | Guard on, always auto (placeholders + send) / always manual |

You can also run `python3 .prd/vault.py mode ask|auto|manual|off` in your terminal.

**Testing real API calls doesn't need the guard off.** With placeholders, Claude runs the call through `vault.py run`, which puts the real key or IP in on your computer, makes the real request, and masks the values in what Claude sees.

### After that

You resend the message with `{{SERVER_IP}}` and `{{DATABASE_URL}}`. From then on:

- **Claude works with the placeholders only.** It runs commands through `vault.py run`, which swaps the real values in on your machine and masks them in the output, so Claude sees `connected to {{SERVER_IP}}`.
- **Config files** are written from templates (`.env.template` → `.env`) without the values ever passing through Claude.
- **To see your docs with real values**, run `python3 .prd/vault.py reveal PRD.md` yourself. It writes `PRD.revealed.md`, which is git-ignored and blocked from Claude.
- **Claude can't read secret files**: `.env`, `.prd/vault.json`, `*.revealed.*`, keys and `.pem` files are blocked by a hook. `.env.example` and `.env.template` stay readable.

What it detects: public IPv4 addresses, connection strings with passwords, managed database hosts (AWS RDS, Azure, MongoDB Atlas, Supabase, Neon, PlanetScale, Upstash and others), **server and database hostnames** (for example `claude-rds.xyz12ab.aws.amazon.com`, `db.yourcompany.com`, `api.prod.yourcompany.com`, anything on a database port such as `:5432`, plus any domain you list in `.prd/guard-watch.txt`, and any address that follows words like "rds endpoint", "db host" or "server"), `KEY=value` lines with secret-like names, API tokens (OpenAI, Anthropic, AWS, GitHub, GitLab, Slack, Google, Stripe, JWTs), private keys, and any value already stored in your vault.

### Vault commands

Run these in your own terminal, inside your project:

```bash
python3 .prd/vault.py set DB_HOST          # store a secret (typed hidden)
python3 .prd/vault.py list                 # names only, never values
python3 .prd/vault.py import .env          # move an existing .env into the vault → .env.template
python3 .prd/vault.py reveal PRD.md        # PRD.revealed.md with real values, for your eyes
python3 .prd/vault.py remove DB_HOST
python3 .prd/vault.py mode auto         # ask | auto | manual | off
python3 .prd/vault.py doctor            # check pop-up, auto-send and permissions
```

Claude uses `run`, `render`, `import`, `mask` and `scan`. Each of these prints placeholders, never values.

### Where the protection applies

| Where you use it | Protection |
|---|---|
| **Claude Code + this plugin** | Full gatekeeping. Hooks block secrets in your messages before Claude sees them, and block Claude from reading secret files. |
| Claude Code, skill folder only (no plugin) | No automatic blocking. Claude follows the placeholder rules and can use the vault, but store secrets with `vault.py set` *before* mentioning them. |
| Claude apps (claude.ai, desktop, mobile) | Rules only. Anything you type in chat has already reached the model. The skill won't repeat or write down your secrets and will ask you to rotate anything sensitive, but it can't un-see it. Don't paste credentials there. |

Fine-tuning: list values that should never be treated as secrets in `.prd/guard-allow.txt`, list your own private domains in `.prd/guard-watch.txt`, and see the tags above for switching modes.

> The guard is a strong safety net, not a sandbox. A determined command could still print a secret in a way the masking doesn't catch, and blocked messages can still appear in Claude Code's local transcript files on your machine. Keep production credentials rotated and least-privilege.

**Requirements:** `python3` on your PATH (preinstalled on most macOS and Linux machines). On Windows, make sure `python3` runs from your terminal.

## Install

### Claude Code (plugin, recommended: includes the secrets guard hooks)

```bash
claude plugin marketplace add loverobusta/prd-plugin
claude plugin install prd-writer@loverobusta-prd
```

Or inside a Claude Code session:

```
/plugin marketplace add loverobusta/prd-plugin
/plugin install prd-writer@loverobusta-prd
```

Start a new session, then run `/prd-writer:prd` with your idea, or just ask Claude to plan or spec something. To update later, run `claude plugin marketplace update loverobusta-prd` then `claude plugin update prd-writer@loverobusta-prd`.

### Claude Code (skill only, no hooks)

Copy the `skills/prd` folder into `~/.claude/skills/` (all projects) or `.claude/skills/` (one project). Then run `/prd`.

### Claude apps (claude.ai / desktop)

1. Download [`dist/prd.zip`](dist/prd.zip).
2. In Claude's settings, open **Skills** and upload the zip.
3. Ask Claude to plan, spec or scope an app or feature.

## Example session

```
you:     /prd I want customers of my generator business to book servicing online
claude:  First, models: research → Opus? build → Sonnet? quick questions → Haiku? auto or suggest?
you:     default
claude:  Step by step (goal → audience → context → rules → PRD), or the PRD straight away?
you:     step by step
claude:  [Step 0] Tell me the idea in your own words…
         … writes product/vague-goal.md, goal.md, audience.md, context.md, instructions.md
         … writes PRD.md and runs a health check: 14/15 ✅, top gaps: …
(later, after building)
you:     I want to get a WhatsApp message when a booking is cancelled
claude:  Adds F-004 to product/features.md, updates the PRD schema and events, asks 2 questions
```

## Repository layout

```
.claude-plugin/
  plugin.json              plugin manifest
  marketplace.json         lets this repo be added as a marketplace
hooks/hooks.json           secrets guard hooks (UserPromptSubmit, PreToolUse)
agents/
  prd-researcher.md        research and heavy work (Opus)
  prd-builder.md           executes build tasks (Sonnet)
  prd-quick.md             quick answers (Haiku)
skills/prd/
  SKILL.md                 entry point: mode router, PRD workflow, quality rules
  references/
    discovery.md           step-by-step goal / audience / context / instructions
    prd-template.md        the 17-section PRD template
    features.md            plain-language feature requests → features.md
    self-review.md         PRD health check, skill retrospective, review-skill
    secrets-guard.md       placeholder rules and vault usage
    models.md              model routing: ask once, classify, delegate, suggest
  scripts/vault.py         vault, masking and hook logic (Python 3, no dependencies)
skills/ask/SKILL.md        /prd-writer:ask (Haiku)
skills/research/SKILL.md   /prd-writer:research (Opus, separate helper)
dist/prd.zip               upload-ready package for Claude apps (main skill)
```

## Contributing

Ideas and bug reports are welcome in [Issues](https://github.com/loverobusta/prd-plugin/issues). Running `/prd review-skill` in your own project produces a ready-made issue text.

## License

MIT. See [LICENSE](LICENSE).
