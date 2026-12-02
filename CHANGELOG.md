# Changelog

## 2.0.0 (2026-12-02)

- **Simplified.** `/prd` now asks a few quick questions (who builds it, stack, MVP size, feature tracking) and writes `PRD.md`.
- **New `/feature` command**: set up once by `/prd`, it turns a plain-language request into `features/feature-{name}.md`, adds it to `features/README.md`, and updates the PRD.
- **Removed**: the secrets guard, model routing, discovery docs and self-review. The guard and model routing now live in [loverobusta/gatekeeper-plugin](https://github.com/loverobusta/gatekeeper-plugin).

## 1.6.0 (2026-12-02)

- **More reliable auto-send**: it works when macOS can't report the app in front, by falling back to your terminal app (Terminal, iTerm2, VS Code, Cursor, Warp, Ghostty, WezTerm and others). It clears the input line before pasting, so the paste is never added to leftover text.
- **Says why**: when a message isn't sent automatically, the block message gives the reason.
- **`vault.py doctor`**: checks mode, pop-up, clipboard, terminal detection and macOS permissions, and shows recent guard events from `.prd/guard.log` (no secret values).
- **Context detection**: an address that follows words like "rds endpoint", "db host" or "server" is treated as a secret even if its name looks harmless.

## 1.5.1 (2026-12-02)

- **Wider hostname detection**: server and database hostnames are now caught, for example `claude-rds.abc123.aws.amazon.com`, `db.company.com`, `api.prod.company.com`, cloud endpoint IDs, and any host on a database port. Public sites such as `www.mongodb.com`, `redis.io`, `github.com` and file names such as `db.config.ts` aren't flagged.
- New `.prd/guard-watch.txt` for your own private domains.

## 1.5.0 (2026-12-02)

- **Selectable options everywhere**: every choice the skill offers (the existing-PRD menu, step by step or PRD straight away, model routing, discovery questions, feature clarifications, fixing health-check gaps, next steps) now uses Claude Code's question picker. You move with the arrow keys and press Enter instead of typing numbers. Without the picker, it falls back to a numbered list.

## 1.4.0 (2026-12-02)

- **Auto-send**: with auto placeholders, the guard now sends the rewritten message for you (on macOS it pastes it and presses Enter in the same terminal), so you don't have to paste it. It falls back to the clipboard if macOS Accessibility permission isn't granted or another app is in front. It never auto-sends twice within 20 seconds.
- The pop-up's first and default option is now "Use placeholders and send automatically (remember my choice)", so you're asked only once per project.
- New setting `"auto_send": false` in `.prd/config.json`.

## 1.3.2 (2026-12-02)

- Repository renamed to `loverobusta/prd-plugin`; the install commands and links are updated. The old `prd-skill` address redirects.

## 1.3.1 (2026-12-02)

- Model routing is now **step 0 of every PRD session**: the skill asks for model choices first (or shows the saved choice in one line), before discovery or any other question. In Claude apps it opens with a one-line model tip.

## 1.3.0 (2026-12-02)

- **Guard modes**: when a message contains credentials, a pop-up (macOS, or Linux with zenity) offers: send with real values once, guard off for the project (testing), auto placeholders (the rewritten message is copied to the clipboard), auto and stop asking, or manual placeholders.
- Tags `#guard-off`, `#guard-off-project`, `#guard-on`, `#guard-auto` and `#guard-manual`, plus `vault.py mode ask|auto|manual|off`.
- When the guard is off, a reminder appears on any message that contains credentials.

## 1.2.0 (2026-12-02)

- **Model routing**: the skill asks once per project which model to use for research, building and quick questions (defaults: Opus, Sonnet, Haiku) and saves the choice in `.prd/config.json`. In auto mode, work goes to new plugin helpers (`prd-researcher`, `prd-builder`, `prd-quick`) on those models; in suggest mode, or in Claude apps, it recommends a model switch for big tasks.
- New shortcuts: `/prd-writer:ask` (Haiku) and `/prd-writer:research` (Opus, separate helper).

## 1.1.0 (2026-12-02)

- **Secrets guard**: a local vault (`.prd/vault.json`) with placeholders such as `{{SERVER_IP}}`. Claude Code hooks block credentials in messages before Claude sees them and stop Claude reading `.env`, vault and revealed files. Commands run through `vault.py run` with output masked; `render`, `import`, `reveal`, `mask` and `scan` handle files.
- **Discovery mode**: step-by-step creation of `product/vague-goal.md`, `goal.md`, `audience.md`, `context.md` and `instructions.md` (must do / never do).
- **Feature mode**: plain-language requests after the build become structured entries in `product/features.md`, and the PRD is kept in sync.
- **Self-assessment**: a 15-point PRD health check after every write, a skill-feedback log, and `/prd review-skill`, which proposes edits to the skill itself.
- PRD template moved to `references/prd-template.md`, with a "Built from" line and a Changelog section added.

## 1.0.0 (2026-12-02)

- First public release of the PRD Writer skill as a Claude Code plugin and an upload-ready zip.
