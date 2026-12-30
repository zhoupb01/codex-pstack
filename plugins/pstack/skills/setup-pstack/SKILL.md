---
name: setup-pstack
description: "Configure models, reasoning budgets, and local Codex custom subagents for $setup-pstack, \"configure pstack models\", \"pstack budget\", or changing pstack's model choices."
---

# Setup pstack

Write `~/.codex/pstack-models.md` for per-role models and reasoning effort, and install `poteto-agent` and `comment-sicko` custom agents into `~/.codex/agents/` when running in local Codex. Skills read `~/.codex/pstack-models.md` on demand.

## Steps

### 1. Detect available models

Inspect the models available in this session (such as `gpt-6.3-astra`, `gpt-6.2-sol`, `gpt-6-luna`, or configured provider models in `~/.codex/config.toml`). Always offer `inherit` and `auto` (both inherit the parent session's model and `model_reasoning_effort`). Each explicit model entry takes `<model> <effort>` using supported `model_reasoning_effort` levels (`ultra`, `max`, `xhigh`, `high`, `medium`, `low`).

### 2. Load current state

Read `~/.codex/pstack-models.md` if present. Start with the defaults in step 5 and overlay any saved `# budget` and role lines. Split each role at the colon, then split only the value on commas. Each panel entry spawns its own subagent, even when all three inherit. Keep at least two arena runners. Offer distinct models or effort tiers when the user wants independent perspectives. The cross-judge pool is an ordered list used to pick one independent cold-context judge.

### 3. Budget, map, and confirm

Ask with `request_user_input` (or concise multiple-choice options in chat) for `large`, `medium`, or `small`. Show the current budget, initially `large`.

For explicit `<model> <effort>` entries, map the reasoning budget across supported levels:

- `large`: `xhigh` for code and judgment roles, `high` for panel and swarm workers.
- `medium`: lower one step (`high` for code and judgment, `medium` for panels and swarm).
- `small`: lower two steps (`medium` for code and judgment, `low` for panels and swarm).

Leave `inherit` and `auto` unchanged. Show each role and its proposed model or list, and confirm or change specific assignments (including panel sizes and judge preference order) with `request_user_input`.

### 4. Validate

Check every explicit model and effort against step 1. Ask again for any unavailable model or unsupported effort.

### 5. Write configuration and install custom agents

Overwrite `~/.codex/pstack-models.md` with the confirmed budget and assignments in this plain format:

```text
# pstack models
# budget: large
feature, refactoring: inherit
bug-fix: inherit
perf-issue: inherit
hillclimb: inherit
judgment and prose: inherit
arena runners: inherit, inherit, inherit
arena cross-judge pool: gpt-6.3-astra xhigh, inherit
swarm workers: inherit
interrogate reviewers: inherit, inherit, inherit
```

When running in local Codex (where `~/.codex/` is writable), copy `../../agents/custom-agents/poteto-agent.toml` and `../../agents/custom-agents/comment-sicko.toml` relative to this file into `~/.codex/agents/poteto-agent.toml` and `~/.codex/agents/comment-sicko.toml` so `poteto-agent` and `comment-sicko` are available as native Codex custom subagents.

### 6. Confirm

Tell the user where `~/.codex/pstack-models.md` (and `~/.codex/agents/*.toml`, if installed) were written. The next skill run reads them automatically. Rerun `$setup-pstack` anytime to update them.

### 7. Offer a verification skill (optional)

Check whether the project has a way to drive the real app for proof (a `.agents/skills/verify-<app>/` skill, or an existing harness). If not, offer once: "want a project-local verification skill, so agents can drive the app the way a user does and prove changes work? I can generate one with `$create-verification-skill`." On yes, run `$create-verification-skill`. On no, move on without pushing.

### 8. Offer a formal verification skill (optional)

Check whether the project already has a formal verification skill (a project skill that runs a model checker, a proof, or another verifier against the code). If not, offer once: "want a formal verification skill, so agents can prove a key property of your code holds in every case in scope, not only the cases tests reach? I can generate one with `$create-formal-verification-skill`." On yes, run `$create-formal-verification-skill`. On no, move on without pushing.
