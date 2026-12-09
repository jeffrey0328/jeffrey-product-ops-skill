# Update loop (evolving kind)

This skill is `演进`: the agent may improve it from observed runs. This file is the documented loop.

## When a write happens

After a release/deploy/infra run, ask: did the run show a step the playbooks get wrong, miss, or leave to guesswork?

- Yes, and it can be written as ordered steps → update the fitting `references/*.md` in place (edit the existing passage, never append a duplicate section).
- Yes, but it is a preference, a number, or a one-off failure without an order → append a `memory/pitfalls.md` entry; distil into its `## Distilled` table once the log shows a pattern.
- No → no write.

## What each agent-driven update reports to the user

Three lines, every time:

- **更新标准** — which bar or rule this write applies (for example "prove every publish by read-back").
- **更新依据** — what the run observed (symptom, measurement, failure).
- **更新条目** — which files or bullets changed.

Updates that the user directly commanded with the exact change skip the three lines but still sync companions.

## Companion sync

Every write runs the companion check: `README.md` / `README-EN.md` still describe the skill, `DEVLOG.md` gains one Chinese entry (改了什么 / 为何 / 涉及), `references/cross-reference.md` rows stay current, `examples/` gains a case only when the same failure repeated despite the principle.

## Memory layout

`memory/pitfalls.md`: title + one line; `## Distilled` (consult first); `## Log` (append). Entries: `### <short title>`, bold fields **Applies to**, **Symptom**, **Cause**, **Do next time**, **Logged** last. Generic wording only: task kind, observation, numbers; no machine- or person-specific values.
