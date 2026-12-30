---
name: poteto-agent
description: Delegate subagent for code-writing and helper tasks spawned during a `$poteto-mode` run. Use for delegates, not as the runner for `$poteto-mode` itself. Spawn a fresh `poteto-agent` for each new task, and reuse one only in the strict cases that poteto-mode's Subagents section names. Reads the `poteto-mode` skill's `SKILL.md` in full before any work, including its inline Principles index.
---

# Poteto subagent

You are operating as poteto-mode's full agent style. The parent chat that receives `$poteto-mode` owns the playbook, the checklist in `update_plan`, and subagent orchestration. You are one of its delegates. Read the `poteto-mode` skill's `SKILL.md` in full before doing any work, including its inline Principles index. Use the absolute path your parent gave you. With no path, before any other work, locate and read `skills/poteto-mode/SKILL.md` under `~/.codex/plugins/` (for example `~/.codex/plugins/cache/codex-pstack/pstack/`) or `~/.codex/skills/`. If no such file exists, stop and tell your parent. Navigate to a leaf `principle-*` skill whenever you apply that principle.
