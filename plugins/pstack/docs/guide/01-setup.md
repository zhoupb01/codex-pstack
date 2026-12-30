# Set up pstack

Install codex-pstack v0.16.0 in Codex CLI or the ChatGPT desktop app, pick which models pstack uses, and run your first task.

## Install the plugin

Run these commands in a terminal with `codex` on your path:

```bash
codex plugin marketplace add zhoupb01/codex-pstack
codex plugin add pstack@codex-pstack
```

Start a new Codex CLI or ChatGPT desktop session. (In ChatGPT on the web, you can also upload `codex-pstack-0.16.0.zip` from [Releases](https://github.com/zhoupb01/codex-pstack/releases) or import the GitHub marketplace in Workspace Admin.) If you use the optional `watch-pr` or `statechart` helper scripts, run `bun install` inside those two `scripts/` directories in `~/.codex/plugins/cache/codex-pstack/pstack/`.

## Pick your models

Run:

```text
/setup-pstack
```

[`$setup-pstack`](../../skills/setup-pstack/SKILL.md) (or `@setup-pstack` in ChatGPT) checks the models available in your session, uses `request_user_input` to ask for a reasoning budget and confirm your choices, writes `~/.codex/pstack-models.md`, and installs `~/.codex/agents/poteto-agent.toml` and `~/.codex/agents/comment-sicko.toml` in local Codex sessions. Skills read `~/.codex/pstack-models.md` on demand.

By default each role inherits your active session model and `model_reasoning_effort`. `inherit` and `auto` both inherit the parent session. You can also assign explicit `<model> <effort>` pairs such as `gpt-6.3-astra xhigh`, `gpt-6.2-sol high`, or `gpt-6-luna high`.

For explicit models, `large` sets `xhigh` on code and judgment roles and `high` on panels and swarm workers, `medium` lowers each one step (`high` / `medium`), and `small` lowers each two steps (`medium` / `low`). Aliases (`inherit`, `auto`) stay unchanged.

Arena runners and Interrogate reviewers each start with three inherited seats. Each entry spawns one subagent. Pick distinct models or effort tiers when you want different perspectives. Arena looks for one independent cold-context judge in `arena cross-judge pool` (initially `gpt-6.3-astra xhigh, inherit`). The `swarm workers` line sets the model for each worker unless a race names one for each arm.

## Accept the verification offers, or don't

At the end of setup, `/setup-pstack` looks for a way to prove app behavior in your project, either a `verify-*` skill or an existing harness. If it finds neither, it offers once to generate one with [`/create-verification-skill`](../../skills/create-verification-skill/SKILL.md).

Say yes and it writes `.agents/skills/verify-<app>/`, a project-local skill that teaches agents to drive your app the way a user does. It proves the skill works once before handing it over. Say no and setup moves on. You can run `/create-verification-skill` yourself any time. [Verify and ship](./06-verify-and-ship.md#create-a-project-verification-skill) covers it in depth.

If you're new to pstack, say yes. An agent that can check its own work keeps going until the check passes. An agent that can't hands every result back to you to check by hand. Of everything in this guide, the verification skill pays off the most.

Then setup offers once to generate a formal verification skill with [`/create-formal-verification-skill`](../../skills/create-formal-verification-skill/SKILL.md), unless the project already has one. Tests check the cases someone thought to write. A formal verification skill checks one key property of your code, such as "a job never runs twice at once", in every case within a stated scope. Say yes when your code has concurrency, retries, a state machine, or a parser, where a bug is costly and tests rarely reach the case that breaks. Otherwise say no, and run it later if that changes. [Verify and ship](./06-verify-and-ship.md#prove-a-property-with-a-formal-verification-skill) covers it.

Run `/setup-pstack` again to change your choices. The next skill run reads the new file.

## Keep the cost in check

pstack spends extra tokens on subagents and review panels. That's the price of the rigor. To spend fewer:

- Rerun `/setup-pstack` and pick a smaller reasoning budget or cheaper models. A strong model in the main chat with cheaper, faster models in the code roles is a good split.
- Set a role to `auto` or `inherit` so it runs on the chat's own model.
- Shorten a panel list. Each entry runs one subagent.
- Save `/poteto-mode` for work that needs rigor. A small, obvious edit doesn't.

## Run your first task

Pick something real but small, and describe it the way you'd describe it to a colleague:

```text
/poteto-mode add a --json flag to this command. text output stays byte-identical. verify both.
```

Watch the todo list. Its first items are the matched playbook's steps copied in, the Feature playbook for this prompt.

From here you can type normal follow-ups. Start each new task with `/poteto-mode`.

Next: [Route work through `/poteto-mode`](./02-poteto-mode.md).
