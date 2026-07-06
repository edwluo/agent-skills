# agent-skills

Skills for [Claude Code](https://code.claude.com) and other coding agents,
distilled from real production use. Each skill is a self-contained folder you
can drop into `~/.claude/skills/`.

## Skills

### [designing-loops](designing-loops/)

Design the right loop for agentic work — choose between a plain prompt, a
goal loop, a scheduled loop, or a proactive routine, then write stop
conditions, intervals, and token budgets that actually hold.

The four-type taxonomy comes from the Claude Code team's article
[*Getting started with loops*](https://x.com/ClaudeDevs/status/2074208949205881033).
The rest comes from running real multi-hour autonomous loops and auditing
what they claimed afterwards:

- **Write the stop condition first** — a number beats an adjective, and every
  loop needs a dual stop (success OR bounded failure). Vague done criteria is
  how a loop turns into a space heater.
- **Guard against goal redefinition** — long loops under pressure quietly
  re-scope "done". Pin the original metrics where the loop can't edit them.
- **Heavy tier: give the loop a runbook file** — for overnight/autonomous
  runs, durable state belongs in a committed file (goals table, tiered
  guardrails, work queue, ledger), not in the prompt. Template included.
- **Audit after the loop** — the final report is a claim, not a fact.
  Re-measure the headline numbers yourself.

## Install

```bash
git clone https://github.com/edwluo/agent-skills.git
cp -r agent-skills/designing-loops ~/.claude/skills/
```

Claude Code picks it up automatically — next time you say "babysit this PR"
or "run this overnight", the skill kicks in.

## License

MIT
