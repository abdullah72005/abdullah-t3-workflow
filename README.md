# abdullah-t3

A skill that runs architect → implementer → tests → reviewer → acceptance natively on T3 Code.

## Use

Start a T3 Code chat in the project's repository on DeepSeek V4.1 Flash (OpenCode Go), default variant, then send:

```
$abdullah-t3 <task>
```

Name any other skills in the same message and the agents get the ones that fit their role:

```
$abdullah-t3 $impeccable $using-superpowers <task>
```

To execute a brief you already approved, say so and name the file.

The main chat only coordinates. Claude Opus 5.5 plans, designs, diagnoses and accepts; DeepSeek explores, implements and reviews. Models are set in one table in [SKILL.md](SKILL.md).

- **UI work:** Opus writes the design (and a static HTML mockup for new screens), DeepSeek builds it, and Opus compares screenshots at acceptance.
- **Failures:** one cheap retry, then Opus diagnoses. At most three correction rounds per batch.
- **Helpers:** an implementer may use read-only helpers, and up to three parallel writers in separate worktrees when the plan allows it.

| File | Loaded by |
|---|---|
| `SKILL.md` | main chat |
| `roles/architect.md` | architect |
| `roles/explorer.md` | explorer |
| `roles/implementer.md` | implementer and its writers |
| `roles/reviewer.md` | reviewer |

## Install

Needs T3 Code with the `claudeAgent` and `opencode` providers, and the `abdullah-architect` and `abdullah-implementer` skills from [abdullah-manual-workflow](https://github.com/abdullah72005/abdullah-manual-workflow) in `~/.claude/skills`, because the role files read their `references/`.

```bash
ln -s "$PWD" ~/.claude/skills/abdullah-t3
```

Paths are absolute. If your clone or home directory differs from `/home/abdullah/projects/abdullah-t3-workflow` and `/home/abdullah`, change `SKILL_DIR` in `SKILL.md` and the reference paths in `roles/`.

## Status

One small end-to-end run passed (2026-12-07), including a deliberate test failure and one correction round. **Everything added after that run is untested:** forwarding skills, UI design and the visual check, diagnosis, adopting an approved brief, helpers and parallel writers, and the tightened brief and snapshot rules. So are review or acceptance sending work back, the stop conditions, and high-risk or multi-batch tasks.

Most rules are enforced by prompt only. T3 sets each child's model, starts it without the parent's history and waits for a child's own helpers; it does not enforce the test, snapshot, review or round-limit gates.
