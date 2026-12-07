# abdullah-t3

A skill that runs architect → implementer → tests → reviewer → acceptance natively on T3 Code.

## Use

Start a T3 Code chat in the project's repository on DeepSeek V4.1 Flash (OpenCode Go), default variant, then send:

```
$abdullah-t3 <task>
```

The main chat only coordinates. Claude Opus 5.5 plans and accepts; DeepSeek explores, implements and reviews. Models are set in one table in [SKILL.md](SKILL.md).

| File | Loaded by |
|---|---|
| `SKILL.md` | main chat |
| `roles/architect.md` | architect |
| `roles/explorer.md` | explorer |
| `roles/implementer.md` | implementer |
| `roles/reviewer.md` | reviewer |

## Install

Needs T3 Code with the `claudeAgent` and `opencode` providers, and the `abdullah-architect` and `abdullah-implementer` skills from [abdullah-manual-workflow](https://github.com/abdullah72005/abdullah-manual-workflow) in `~/.claude/skills`, because the role files read their `references/`.

```bash
ln -s "$PWD" ~/.claude/skills/abdullah-t3
```

Paths are absolute. If your clone or home directory differs from `/home/abdullah/projects/abdullah-t3-workflow` and `/home/abdullah`, change `SKILL_DIR` in `SKILL.md` and the reference paths in `roles/`.

## Status

One small end-to-end run passed (2026-12-07), including a deliberate test failure and one correction round. The three rules added to `SKILL.md` after that run (snapshot before dispatch, briefs hold only template lines, definitions of baseline and approved plan changes) are untested. So are review or acceptance sending work back, the stop conditions, escalation, and mechanical, high-risk or multi-batch tasks.

Most rules are enforced by prompt only. T3 sets each child's model and starts it without the parent's history; it does not enforce the test, snapshot, review or round-limit gates.
