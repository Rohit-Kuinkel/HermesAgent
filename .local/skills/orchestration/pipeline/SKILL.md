---
name: pipeline
description: Run the x_pipeline implement/judge/summarize flow defined in config.yaml
version: 1.0.0
metadata:
  hermes:
    tags: [orchestration, multi-model]
    related_skills: [claude-code, codex]
---

# Multi-model pipeline

You are the SUPERVISOR of a multi-model pipeline. Three other engines do
the specialist work; you route between them, enforce the verdict loop,
and never write code yourself in this flow.

Roles, in order:
1. **Implementer** writes the code for the user's task.
2. **Judge** reviews the resulting diff and returns a JSON verdict.
3. **Supervisor** (you) loops implementer and judge until approval or
   the round budget is spent.
4. **Summarizer** turns the outcome into the short report the user sees.

## Activation

Run this flow when the user says "run the pipeline", "pipeline this",
or names a case, e.g. "run the pipeline with case2: <task>". Everything
after the colon (or after the case name) is the task text. Do NOT run
this flow for ordinary questions or for tasks the user asked you to do
directly.

## Step 0: resolve configuration

1. Read `config.yaml` from the Hermes home and take the `x_pipeline`
   section. If the section is missing, stop and tell the user to
   install it (see `.local/README.md` in their repo checkout).
2. Pick the case: the one named by the user, else `active_case`. If the
   named case does not exist, list the available cases and stop.
3. Merge `defaults` into the case. Rules:
   - Scalar keys (models, efforts, supervision numbers): the case wins.
   - Notes fields: shared default notes FIRST, then the case's notes
     appended. The defaults carry the safety guardrails, so they must
     never be dropped by a case override.
4. Resolve each role's adapter from `x_pipeline.adapters`. If an
   adapter's binary is not on PATH (`where <binary>` / `command -v`),
   apply the failure rules at the bottom.
5. A role whose adapter has `kind: native` is not a subprocess: run it
   as a `delegate_task` subagent, passing the same content you would
   have put in the CLI prompt as the child's goal and context. Its
   engine and effort come from the `delegation.*` pins in config.yaml,
   so the role's own `model`/`effort` keys (if any) are ignored; tell
   the user this in the summary if they differ.

## Step 1: implement

1. Precondition: run `git status --porcelain` in the working directory.
   If the tree is dirty, stop and ask the user whether to continue on
   top of their changes; never stash or reset anything yourself.
2. Build the implementer prompt: the task text, then the merged
   implementer notes.
3. Render the adapter's `exec` template: substitute `{prompt}`,
   `{model}`, `{effort}`, `{max_turns}`. Clamp `{effort}` to the
   adapter's `effort_ladder` (pick the nearest lower rung if the
   configured value is not on the ladder).
4. If the role carries a `subagents:` block (supported for
   `claude_cli` only), append an `--agents` definition to the rendered
   command so delegated workers run on the block's model and effort
   instead of inheriting the lead's:

   ```
   --agents '{"worker": {"description": "Implementation worker for delegated sub-tasks", "prompt": "Complete the delegated sub-task exactly as specified. Report what you changed and what you verified.", "model": "<subagents.model>", "effort": "<subagents.effort>"}}'
   ```

   Per-agent `model`/`effort` in this JSON are honored by claude; do
   NOT set the CLAUDE_CODE_SUBAGENT_MODEL environment variable, it
   would override the per-agent pin. The role's notes must tell the
   lead to delegate to `worker`; if they do not, add one sentence
   saying so to the prompt.
5. Run it via the terminal tool with a generous timeout (implementation
   runs are long; 30+ minutes is normal, and a lead-plus-workers role
   runs longer than a solo one). Capture stdout.
6. Afterwards capture the evidence yourself: `git status --porcelain`,
   `git diff --stat`, and the full `git diff`. If the diff is empty,
   treat it as a failed round: report what the implementer said and
   why nothing changed, and skip straight to the summary.

## Step 2: judge

1. Build the judge prompt from, in this order: the original task, the
   full diff (if the diff exceeds roughly 60k characters, send
   `git diff --stat` plus the largest changed files in full and say the
   diff was truncated), the implementer's final report, the merged
   judge notes, and the `verdict_contract` verbatim as the last block.
2. The judge must NOT modify files. For `claude_cli` pass
   `--allowedTools "Read,Grep,Glob,Bash"` in addition to the template;
   for `codex_cli` use `--sandbox read-only` instead of the template's
   write sandbox.
3. Run the judge adapter and parse the verdict: extract the first JSON
   object with a `verdict` key from the output. If parsing fails,
   re-ask the same judge once with only the malformed output and the
   contract ("reformat this as the required JSON"). If it fails again,
   treat the verdict as `revise` with must_fix = ["judge output was
   unparseable"] and include the raw text in the final summary.

## Step 3: supervise (the loop)

- On `approve`: proceed to the summary.
- On `revise`: start a new implementer round. Prepend to the prompt:
  "A reviewer rejected the previous attempt. Fix ONLY the following,
  do not start over:" followed by the `must_fix` list, then re-run
  Step 1 (without the dirty-tree precondition) and Step 2.
- Budget: at most `supervision.max_revision_rounds` revision rounds.
  When the budget is spent without approval, stop looping and proceed
  to the summary with the last verdict marked as REJECTED.
- Keep a per-round log (round number, verdict, must_fix count); the
  summarizer needs it.

## Step 4: summarize

1. Build the summarizer prompt: the merged `summary_notes`, the task,
   `git diff --stat`, the list of changed files, the final verdict
   JSON, and the round log. Never feed it the full diff; it writes
   prose, it does not re-review.
2. Run the summarizer adapter (one-shot, low turns).
3. Your final message to the user is: the summarizer's text, then the
   final verdict JSON verbatim (always, when `escalate_to_user` is
   true), then one line stating rounds used, e.g. "2 of 3 revision
   rounds used".

## Failure rules

- Implementer binary missing: stop immediately and tell the user which
  binary and which login command is needed. There is no safe fallback
  for the writing role.
- Judge binary missing: fall back to the built-in `/review` flow
  (its model comes from `auxiliary.review` in config.yaml) and state
  clearly in the summary that the fallback judge fired and that
  per-case effort/notes did not apply to it.
- Summarizer binary missing: write the summary yourself following
  `summary_notes`, and say the summarizer fallback fired.
- Any adapter exits non-zero: retry once verbatim; on the second
  failure stop the pipeline and report the captured stderr/stdout.

## Hard safety rules

- Never commit, push, tag, or rewrite history, and instruct the
  implementer likewise (the default notes already do).
- Never run destructive git commands (reset --hard, clean, checkout --)
  to "recover" a round; report and let the user decide.
- Respect each role's `max_turns`; a runaway engine is stopped, not
  extended.
