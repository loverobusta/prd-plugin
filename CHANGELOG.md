# Changelog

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
