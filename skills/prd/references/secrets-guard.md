# Secrets guard

Goal: the agent works with **placeholders only** (`{{SERVER_IP}}`, `{{DB_HOST}}`, `{{DATABASE_URL}}`), never with real credentials. Real values live in `.prd/vault.json` on the user's computer. A script swaps them in when a command runs and masks them again in anything printed back.

## How it is enforced

| Where | What stops a leak |
|---|---|
| Claude Code with the `prd-writer` plugin | **Hooks.** A message containing an IP, DB endpoint, connection string, `KEY=value` secret, API token or private key is **blocked before Claude sees it**. The values are saved to the vault and the user is told which placeholders to use. Tool calls that try to read `.env`, `.prd/vault.json` or `*.revealed.*` files are denied. |
| Claude Code, skill copied without the plugin | Instructions below plus the vault script. No automatic blocking, so remind the user to store secrets with `set` before mentioning them. |
| Claude apps (claude.ai, desktop, mobile) | Instructions only. Anything typed into the chat has already been read by the model, so the rules below limit spreading it, not seeing it. Say this honestly the first time it matters. |

## Rules (always)

1. **Never write a real credential** into `PRD.md`, `product/*.md`, `features.md`, code, commits, commands or replies. Use `{{NAME}}` placeholders; in deployment notes list env var **names** only.
2. **Never ask the user to paste a secret into the chat.** Ask them to store it themselves, in their own terminal:
   `python3 .prd/vault.py set DB_HOST` (the value is typed hidden).
3. **Never read** `.prd/vault.json`, `.env` / `.env.*` (except `.env.example` / `.env.template`), `*.revealed.*`, `*.pem`, or SSH keys. Never run `env`, `printenv`, or anything else that dumps them.
4. **Using a secret in a command:**
   `python3 .prd/vault.py run -- "ssh deploy@{{SERVER_IP}} 'systemctl status app'"`
   Values are also exported as env vars, so `$DB_PASSWORD` works inside the command. Output comes back masked.
5. **Putting secrets into a config file:** edit a template that uses placeholders, then render it. Never write values by hand.
   `python3 .prd/vault.py render .env.template .env` (it reports how many were filled, never the contents).
6. **An existing `.env`:** `python3 .prd/vault.py import .env` moves its secret values into the vault and writes `.env.template` with placeholders. Ports, flags and modes stay as plain text.
7. **Showing real values to the user ("reprint"):** the user runs `python3 .prd/vault.py reveal PRD.md` in their own terminal. That writes `PRD.revealed.md` with real values filled in. It is git-ignored and the agent may not read it.
8. **If a real value shows up anyway** (the user pasted one in a chat app, or `#guard-off` was used):
   - Don't repeat it. Refer to it by a placeholder from then on (`{{SERVER_IP}}`).
   - Tell the user once, plainly: the value was visible to the AI in this conversation. Suggest storing it with `set`, and rotating it if it is a password, token or key.
   - If it landed in a file, run `python3 .prd/vault.py mask FILE`.
9. Before finishing any PRD or feature write-up, run `python3 .prd/vault.py scan <file>` when the script is available, and fix anything it reports.

## First-time setup in a project

If `.prd/vault.py` doesn't exist and you can run commands, run the script from this skill's folder:
`python3 <skill-dir>/scripts/vault.py init`
That creates `.prd/` (with `vault.py`, `config.json`, `guard-allow.txt` and an empty vault) and adds the git-ignore rules. Then tell the user:

> Secrets are kept in `.prd/vault.json` on your computer and never shown to me. To add one, run `python3 .prd/vault.py set NAME` in your terminal and refer to it as `{{NAME}}` in chat.

## Guard modes (the user's choice)

When a message contains credentials, the hook asks the user with a pop-up, or follows the saved mode:

| Mode | Behaviour |
|---|---|
| `ask` (default) | A pop-up offers: placeholders + auto-send (remember) · placeholders + auto-send (once) · real values once · guard off for the project · manual placeholders |
| `auto` | Block, save to the vault, copy the rewritten message (with placeholders) to the clipboard, and on macOS paste it and press Enter automatically |
| `manual` | Block, save to the vault, list the placeholder names for the user to use |
| `off` | No checks (for testing). A reminder appears whenever a message contains credentials. |

If a message arrives that the guard just rewrote (it contains only placeholders), treat it as the user's real request and carry on normally.

The user switches modes with a tag at the start of a message (`#guard-off` for one message, `#guard-off-project`, `#guard-on`, `#guard-auto`, `#guard-manual`) or by running `python3 .prd/vault.py mode <mode>`. Never change the mode yourself, and never suggest turning the guard off just to make your work easier.

If the user wants to switch the guard off "to test real API calls", tell them once that it isn't needed. `vault.py run` makes the real call with the real values on their computer; only Claude's view is masked. Then respect their choice.

If the guard is off and real values appear in the conversation, still follow rules 1 and 8: don't copy them into files, docs or commits.

## Tuning

- `.prd/guard-allow.txt` lists values that are never treated as secrets (one per line), such as a public demo IP.
- `.prd/guard-watch.txt` lists domains that are always treated as secrets (one per line), such as `mycompany.internal`.
- If a hostname that looks like a server or database (for example one with `rds`, `db`, `prod` or `internal` in it, or a cloud endpoint ID) slips through in a message, treat it like any other secret: use a placeholder and tell the user once.
