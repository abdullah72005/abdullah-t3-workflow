# abdullah-t3

A skill that runs architect → implementer → tests → reviewer → acceptance natively on T3 Code.

## Use

Start a T3 Code chat in the project's repository on DeepSeek V4.1 Flash (OpenCode Go), default variant, then send:

```
$abdullah-t3 <task>
```

Name any other skills in the same message and the agents get the ones that fit their role. Naming `$abdullah-skills` offers every installed skill in its table:

```
$abdullah-t3 $abdullah-skills <task>
```

To execute a brief you already approved, say so and name the file.

The main chat only coordinates. Claude Opus 5.5 plans, designs, diagnoses and accepts; DeepSeek explores, implements and reviews. Models are set in one table in [SKILL.md](SKILL.md).

- **Batches:** as few as quality allows. More than one waits for your approval.
- **Git:** local commits by default. Ask for pushes or pull requests in the task ("push every batch") and the main chat does them.
- **UI work:** Opus writes the design (and a static HTML mockup for new screens), DeepSeek builds it, and Opus compares screenshots at acceptance.
- **Failures:** one cheap retry, then Opus diagnoses. At most three correction rounds per batch.
- **Helpers:** an implementer may use read-only helpers, and up to four parallel writers in separate worktrees. The plan sets how many, preferring speed where quality allows.
- **Heavy checks** (app builds, emulator runs, screenshots) are run once by the main chat, after the quick checks pass.
- **No stray runs:** agents run builds and device checks in the foreground, touch only processes they started, and stop if someone else has taken over their task.
- **Changed the skill during a run?** Tell the main chat the workflow changed; it rereads it and updates the remaining batches.

| File | Loaded by |
|---|---|
| `SKILL.md` | main chat |
| `roles/architect.md` | architect |
| `roles/explorer.md` | explorer |
| `roles/implementer.md` | implementer and its writers |
| `roles/reviewer.md` | reviewer |

## Install

Needs T3 Code with the `claudeAgent` and `opencode` providers, and the `abdullah-architect` and `abdullah-implementer` skills from [abdullah-manual-workflow](https://github.com/abdullah72005/abdullah-manual-workflow) in `~/.claude/skills`, because the role files read their `references/`. The testing rule is read from `~/.agents/skills/abdullah-skills/references/testing.md`.

```bash
ln -s "$PWD" ~/.claude/skills/abdullah-t3
```

Paths are absolute. If your clone or home directory differs from `/home/abdullah/projects/abdullah-t3-workflow` and `/home/abdullah`, change `SKILL_DIR` in `SKILL.md` and the reference paths in `roles/`.

## Status

One small proof run passed (2026-12-07), and it has since run on two real projects, including multi-batch UI work and review and acceptance sending work back. **Not yet run:** parallel writers, the quick/heavy check split, the stray-run guards, and the launch-first rule against announcing a dispatch without making it.

Most rules are enforced by prompt only. T3 sets each child's model, starts it without the parent's history and waits for a child's own helpers; it does not enforce the test, snapshot, review or round-limit gates.
