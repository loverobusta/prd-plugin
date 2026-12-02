# Model routing

Use the right model for each kind of work: big models for research and hard thinking, a mid model for building, a small fast model for quick questions.

| Kind of work | Examples | Default |
|---|---|---|
| **Research / heavy** | Competitor or market research, evidence for the "Why", turning discovery notes into docs, drafting a full PRD, architecture and schema design, `/prd review-skill` | **Opus** |
| **Execute / build** | Coding a task from the Task Breakdown or an F-00X feature, running commands and tests, wiring the DB and config, editing docs from a clear instruction | **Sonnet** |
| **Quick question** | "What's a junction table?", "Where is login specified?", "Is F-003 shipped?", yes/no, one-paragraph answers | **Haiku** |

## 1. Ask at the start (once per project)

This is **Step 0 of every PRD session**: it comes before the discovery-or-PRD question, before reading code, and before any other question. If `.prd/config.json` has no `"models"` key, ask these as **selectable options in one call** (`AskUserQuestion` in Claude Code), with the headers `Research`, `Build`, `Quick Qs` and `Mode`, and the recommended option first in each. If models are already saved, just show them in one line and continue:

1. Model for **research and heavy tasks**: Opus *(recommended)* · Sonnet · Fable (if the account has it)
2. Model for **building / executing**: Sonnet *(recommended)* · Opus · Haiku
3. Model for **quick questions**: Haiku *(recommended)* · Sonnet
4. **Mode**: **Auto** *(recommended: hand each task to a helper on the chosen model)* · **Suggest only** *(keep everything in this session and just recommend switching)*

If the user says "default" or skips, use the recommended answers. Save the choice in `.prd/config.json`, keeping the keys that are already there:

```json
{
  "guard": true,
  "models": { "research": "opus", "execute": "sonnet", "quick": "haiku", "mode": "auto" }
}
```

To change it later, the user says "change models" or `/prd models`. Ask the same questions again and update the file.

## 2. Classify every request

Before acting, decide which kind of work the request is. If it mixes kinds (for example "research payment gateways and then add one"), split it: research first, then build.

## 3. Route it

### Claude Code, mode "auto"
- **Research / heavy** → delegate to the `prd-researcher` helper with `model` set to `models.research`.
- **Execute / build** → delegate each task to the `prd-builder` helper with `model` set to `models.execute`. Small edits you can do in a few seconds, do directly.
- **Quick question** → delegate to the `prd-quick` helper with `model` set to `models.quick`, or answer directly if the answer is already in your context.
- The helpers are plugin agents. Call them by the name your agent list shows (usually `prd-writer:prd-researcher`, `prd-writer:prd-builder` and `prd-writer:prd-quick`). If they're not available (skill installed without the plugin), use a general-purpose helper with the same `model` value. If you can't set a model at all, fall back to "suggest" mode.
- Tell the user in a few words which helper and model you used ("Researching on Opus…"). Don't explain the routing beyond that.

### Claude Code, mode "suggest", or anything that has to stay in the main session
A skill can't change the main session's model. When the main model is a poor fit for a **sizeable** task, add one line before starting:
- Heavy work on a small model: "Tip: this is research-heavy. `/model opus` will give a better result."
- A long build on Opus: "Tip: for this build, `/model sonnet` is faster and uses less of your limits."
- Only for sizeable tasks, once per kind of task per session. Never nag on small requests.

### Shortcuts the user can type
- `/prd-writer:ask <question>` runs on Haiku: a fast answer about the PRD or code. Mention it the first time the user asks a quick side question. (Claude Code's built-in side-question command uses the session's model, and a plugin can't change that.)
- `/prd-writer:research <topic>` runs on Opus in a separate helper and returns findings with sources.

### Claude apps (claude.ai, desktop, mobile)
You can't switch models or start helpers on another model there. When the task is sizeable and the model choice clearly matters, suggest it once in one line: "For this research, pick **Opus** in the model menu; for quick questions, **Haiku** is enough." Then continue on the current model.

## Rules
- Respect the user's saved choice over these defaults.
- Never pick a bigger model "just in case". Match the model to the work.
- Secrets rules apply to every helper: placeholders only.
