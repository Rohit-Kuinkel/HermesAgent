# .local: multi-model pipeline config for Hermes

## What this is

Templates for running a **multi-model implement/judge/summarize pipeline**
on top of Hermes Agent, paid for entirely by **two consumer subscriptions**
(an Anthropic Claude plan used through the Claude Code CLI, and an OpenAI
plan used through the Codex CLI). No pay-per-token API keys anywhere.

The flow, per "case" (a named preset in the config):

| Role | What it does | Example (case1) |
|---|---|---|
| Implementer | writes the code | gpt-5.6-sol via `codex exec` |
| Judge | reviews the diff, returns a JSON verdict | claude-fable-5 via `claude -p` |
| Supervisor | loops implementer/judge until approval | the Hermes agent itself |
| Summarizer | writes the short report you read | claude-haiku-4-5 via `claude -p` |

Two files live here:

- `config.yaml`: Hermes user config with our custom `x_pipeline` section
  (cases, adapters, models, thinking effort, notes to each role).
- `skills/orchestration/pipeline/SKILL.md`: the skill that teaches the
  Hermes agent how to execute `x_pipeline`.

## Why this folder is not tracked

This repo is a clone of upstream `hermes-agent` and gets merged weekly.
Nothing in the repo itself may be modified, or the merges stop being
clean. Hermes reads its config exclusively from your **Hermes home**
(never from the repo), so these files are templates you install there
once. `.local/` is excluded via `.git/info/exclude` (machine-local, not
a tracked file), so `git status` stays clean. If you re-clone the repo,
re-add that exclude entry:

```
echo ".local/" >> .git/info/exclude
```

## What you need before using it

1. **Hermes installed** (the upstream installer, see the repo README).
2. **Claude Code CLI** installed and logged in with a Claude Pro/Max
   subscription: run `claude` once and complete the login. The pipeline
   shells out to `claude -p`, which bills your plan quota, not an API key.
   Do NOT use Hermes' native Anthropic OAuth provider for this; per
   Hermes' own docs it needs paid Max overage credits and does not work
   on Pro at all.
3. **Codex CLI** installed and logged in with a ChatGPT subscription:
   `codex login`. Hermes' `openai-codex` provider reuses the same OAuth,
   so the supervisor also runs on that plan.
4. Both `claude` and `codex` reachable on PATH from wherever Hermes runs.

## Install

Your Hermes home is `%LOCALAPPDATA%\hermes` on native Windows,
`~/.hermes` on Linux/WSL.

**Windows (PowerShell):**

```powershell
$H = "$env:LOCALAPPDATA\hermes"
# Skill: safe to copy as-is; user skills are never touched by hermes update
New-Item -ItemType Directory -Force "$H\skills\orchestration\pipeline" | Out-Null
Copy-Item .local\skills\orchestration\pipeline\SKILL.md "$H\skills\orchestration\pipeline\"
# Config: only copy wholesale if you have NO existing config.yaml there.
# Otherwise MERGE the sections from .local\config.yaml into your file
# (model, agent, delegation, auxiliary.review, x_pipeline).
if (-not (Test-Path "$H\config.yaml")) { Copy-Item .local\config.yaml "$H\config.yaml" }
```

**Linux / WSL (bash):**

```bash
H=~/.hermes
mkdir -p "$H/skills/orchestration/pipeline"
cp .local/skills/orchestration/pipeline/SKILL.md "$H/skills/orchestration/pipeline/"
[ -f "$H/config.yaml" ] || cp .local/config.yaml "$H/config.yaml"
# if config.yaml already exists, merge the sections from .local/config.yaml by hand
```

The merge warning exists because `hermes setup` writes gateway, tool,
and credential settings into `config.yaml`; blindly overwriting an
existing file would wipe them.

## Use

```
hermes
> run the pipeline: add retry logic to the gateway reconnect path
> run the pipeline with case2: refactor the cron liveness helper
```

Switch the default case (the `--force` only skips an advisory notice
about custom keys; the value is saved either way):

```
hermes config set x_pipeline.active_case case2 --force
```

## Customize

- **New case:** copy a `cases:` block in `x_pipeline`, rename it, and
  reassign `adapter`/`model`/`effort`/`notes` per role. Case notes are
  appended to the shared `defaults` notes, so guardrails always apply.
- **New engine:** add one block under `adapters:` with an `exec`
  template (`{prompt} {model} {effort} {max_turns}` placeholders) and
  its `effort_ladder`, then reference it from any case.
- **Judge strictness / role instructions:** edit the `notes` and
  `verdict_contract` text blocks; no code involved.

## Known caveats

- The codex adapter passes model and effort as `-c model="..."` and
  `-c model_reasoning_effort="..."`; verify those two override keys
  once against your installed codex version and adjust the template if
  needed.
- The built-in `/review` is only the emergency fallback judge; it has
  no per-case effort or notes (Hermes' `auxiliary.review` supports only
  provider/model/base_url/api_key/api_mode).
- After the weekly upstream merge, run `hermes doctor` once. The
  `x_pipeline` section is ours and always survives, but the handful of
  native keys we set (`model`, `agent.reasoning_effort`, `delegation.*`,
  `auxiliary.review`) could in principle be renamed upstream.
