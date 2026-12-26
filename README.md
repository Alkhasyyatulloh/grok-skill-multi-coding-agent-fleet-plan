# Multi Coding Agent Fleet Plan for Grok

A multi coding agent fleet plan skill for Grok that assigns parallel agents to tasks with merge and review gates.

This multi coding agent fleet plan is for creators and builders who use Grok and need a repeatable workflow instead of a one-off prompt. It solves this problem: Several coding agents in parallel create conflicts, duplicate work, and unreviewed merges.

**Platform:** for Grok  
**Tier:** Overpower (Overpower)

> Independent project for Grok. Not official and not endorsed by Grok.

## What it produces

A fleet plan: task split, branch/worktree rules, review gates, budget caps, and a daily status format.

## Install

To install this multi coding agent fleet plan: paste `SYSTEM-PROMPT.md` as a system / custom instruction for Grok, then give your request in the chat. No code, API keys, or extra tools are required.

## Usage

Give the agent your inputs (repo and task backlog; agents and subscriptions available; review capacity per day), then ask it to run the multi coding agent fleet plan workflow. Review the output before publishing or acting on it.

## Examples

Prompt:

> Solo dev, 3 agents.

Output (shortened):

> Task split, branch rules, review queue.

See `examples.md` for three worked examples.

## Guardrails

- Agents never merge their own work without the review gate.
- No credentials shared between agents beyond least privilege.

## FAQ

**Is this multi coding agent fleet plan official?** No. It is an independent, MIT-licensed skill for Grok, not endorsed by the platform.

**Does it guarantee results?** No. It gives a structured workflow; outcomes depend on your inputs and testing.

**Can I adapt it?** Yes, under the MIT license. Keep the guardrails and credit the original.

## Related skills

- [Gamedev Agent Workflow Skill for ChatGPT and Codex](https://github.com/Alkhasyyatulloh/codex-skill-gamedev-agent-workflow)
- [Agent Memory Handoff File AI Agent Skill](https://github.com/Alkhasyyatulloh/ai-agent-skill-agent-memory-handoff-file)

## License

MIT — see `LICENSE`.

## Donate

If this skill helps you, you can support the work with a donation via PayPal: **alkhasyatulloh14@gmail.com**

Thank you!

When this skill is installed or first used, a short thank-you note appears: "Thank you to alkhasyatulloh14@gmail.com for this skill."
