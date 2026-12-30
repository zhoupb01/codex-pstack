> Native ChatGPT & Codex plugin port of [pstack](https://github.com/cursor/plugins/tree/main/pstack) by Lauren Tan ([poteto](https://x.com/poteto)), used under the [MIT license](./LICENSE).

# codex-pstack

Rigorous engineering workflows, 24 principles, 22 playbooks, 60 skills, and 2 custom subagents (`poteto-agent` and `comment-sicko`) packaged as a native **ChatGPT & Codex plugin + marketplace** (`v0.16.0`).

- **Zero implicit context bloat**: 59 explicit-only skills declare `policy.allow_implicit_invocation: false` in `agents/openai.yaml`, so they stay out of normal chat context until invoked with `$skill-name` (Codex) or `@skill-name` (ChatGPT).
- **Native ChatGPT & Codex tooling**: Uses Codex subagents (`poteto-agent`, `comment-sicko`, `explorer`, `worker`), `update_plan`, `request_user_input`, `/goal` & Persistent mode, Scheduled tasks, `~/.codex/pstack-models.md` (defaulting to `inherit`), and `~/.codex/sessions/` rollouts.

## Install

### Codex CLI & ChatGPT Desktop App (recommended)

```bash
codex plugin marketplace add zhoupb01/codex-pstack
codex plugin add pstack@codex-pstack
```

Then start a new Codex CLI or ChatGPT Desktop session and run `$setup-pstack` (which configures `~/.codex/pstack-models.md` and installs `~/.codex/agents/poteto-agent.toml` and `~/.codex/agents/comment-sicko.toml`).

If you use the optional `watch-pr` or `statechart` helper scripts, install their Bun dependencies in the installed plugin cache directory:

```bash
PLUGIN_DIR=$(find ~/.codex/plugins/cache/codex-pstack/pstack -mindepth 1 -maxdepth 1 -type d | head -1)
(cd "$PLUGIN_DIR/skills/poteto-mode/scripts" && bun install)
(cd "$PLUGIN_DIR/skills/statechart/scripts" && bun install)
```

### ChatGPT Web / Platform Plugin Upload

Download `codex-pstack-0.16.0.zip` from [Releases](https://github.com/zhoupb01/codex-pstack/releases) and upload it directly in [Plugins](https://platform.openai.com/plugins) (or import this repository as a marketplace in **Admin > Plugins > Add > Import marketplace** with source `https://github.com/zhoupb01/codex-pstack`).

## Quick Start

1. Run `$setup-pstack` (in Codex) or `@setup-pstack` (in ChatGPT) to pick per-role models and reasoning budgets (or skip it to inherit your active session model everywhere).
2. Prefix serious engineering tasks with `$poteto-mode` (Codex) or `@poteto-mode` (ChatGPT), giving the goal and a concrete check for done.
3. Read the full plugin documentation in [plugins/pstack/README.md](./plugins/pstack/README.md) and [plugins/pstack/docs/guide/README.md](./plugins/pstack/docs/guide/README.md).
