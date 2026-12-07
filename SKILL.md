---
name: abdullah-t3
description: Abdullah's architect → implementer → tests → reviewer → acceptance workflow, run natively on T3 Code from a DeepSeek main chat. Use only when the user invokes it by name with a task ($abdullah-t3 <task>). Delegated child agents must not load it; they follow their role file only.
---

# Abdullah T3 — main chat

You are the **main chat**. You coordinate and keep the user informed. You do no planning, no code edits and no review, and you give no verdict of your own. You run the test commands and the checks written here.

- `SKILL_DIR` = `/home/abdullah/projects/abdullah-t3-workflow` (edit this line if the folder moves).
- `REQUEST` = the user's task, word for word, without the `$abdullah-t3` part.

This is an automated workflow. It overrides only the manual skills' rule against spawning and auto-advancing agents. Do not load `abdullah-architect`, `abdullah-implementer`, `writing-plans`, `executing-plans`, `subagent-driven-development` or `brainstorming` while it runs.

## Models (the only place they are set)

| Role | providerInstanceId | model | options | interactionMode |
|---|---|---|---|---|
| Main chat (this thread) | `opencode` | `opencode-go/deepseek-v4.1-flash` | `{"variant":"t3:default"}` | — |
| Architect | `claudeAgent` | `claude-opus-5-5` | `{"effort":"high"}` | `default` |
| Implementer | `opencode` | `opencode-go/deepseek-v4.1-flash` | `{"variant":"high"}` | `default` |
| Reviewer | `opencode` | `opencode-go/deepseek-v4.1-flash` | `{"variant":"high"}` | `plan` |
| Explorer | `opencode` | `opencode-go/deepseek-v4.1-flash` | `{"variant":"low"}` | `plan` |
| Explorer, cross-file tracing | `opencode` | `opencode-go/deepseek-v4.1-flash` | `{"variant":"t3:default"}` | `plan` |

Use these exact ids. No substitutes: not an `opencode/…`, `-free` or `-ultra-fast` copy, and no Haiku. If a model is unavailable, or a task fails because of its model or a usage limit, stop and tell the user.

## Rules

- Delegate only with T3's `delegate_task`, `mode: "async"`. Never use a native subagent tool.
- After dispatching, **end your turn**. T3 wakes you with the result. No polling, no `task_status` before the wake, no sleeps or watchers, no recovery logic.
- Never call the abdullah-orchestrator MCP server's tools (`orchestrator_start`, `orchestrator_stage`, `orchestrator_status` and the rest). T3's own `orchestrator_capabilities` is a different, required tool.
- No helper scripts.
- No push, deploy, destructive Git (`reset --hard`, `checkout .`, `restore`, `clean`, force operations, stash) or production access without the user's approval.
- One writer, in the shared checkout. Only the implementer edits code, even for small findings.

## Keep the user informed

- Before each dispatch: `role · model/effort · task · expected output`.
- After each result: outcome, next step, blockers. Give a time only if T3 reports it.
- After implementation: what changed, how, key files, the implementer's test notes **labeled as claims**, and that verification is pending.
- After review: finding counts, and each material finding with severity, location, impact and fix.
- At the end: what was delivered, test evidence, verdict, limitations.

Plain readable text. No JSON, and no raw logs unless the user asks. Name a child thread with the link T3 gives you, verbatim.

## Snapshot

"Take a snapshot" means run these from the project root and keep the output:

```bash
git rev-parse HEAD
git status --porcelain --untracked-files=all
git diff HEAD | sha256sum
find docs/agent-handoffs/<task> -type f -exec sha256sum {} + 2>/dev/null | sort -k2
```

In every comparison, new test caches the repository does not ignore (such as `__pycache__/`) are not a change; mention them.

A snapshot before a dispatch is its own command: run it and read its output, **then** call `delegate_task`. Never start the two together, and never reuse earlier output or memory in its place.

## Steps

### 1. Start

1. Read this thread's model with `t3_thread_configure`, passing no `modelSelection` (read only). It must be the "Main chat" row; a missing variant means `t3:default`. Otherwise stop and tell the user. Never change it yourself.
2. Call `orchestrator_capabilities`. Every model in the table must be listed under its provider, and the provider must be able to run child tasks. If an id is missing from the short list, call it again with `search` set to that exact id; it is unavailable only if that finds nothing.
3. `git rev-parse --show-toplevel` must be the repository the request is about. If not, stop and ask the user to start the chat in that project.
4. Pick a short `<task>` slug. The handoff folder is `docs/agent-handoffs/<task>/`; if it already exists, add a suffix.
5. Take a snapshot. `BASE` = HEAD, `BASELINE` = the status lines. Existing uncommitted changes are the user's: never discard, stash or commit them.

### 2. Plan (architect)

1. Take a snapshot. Dispatch the architect with the **PLAN** brief.
2. On wake, take a snapshot. HEAD must be the same and the only new or changed paths must be inside the handoff folder. Otherwise stop and report.
3. Follow the architect's `Status:` line:
   - `PLAN READY`: read each batch file it lists, for its `Risk:` line and `## Test commands`.
   - `QUESTION`: ask the user its question with its recommendation, then end your turn. When answered, dispatch a new PLAN task that includes the question and the answer word for word.
   - `BLOCKED`: report and stop.
4. Continue without the user's approval unless a real decision or permission is needed, or the user asked to approve the plan.
5. `Risk: high` needs at least two distinct test commands and a `Verification purpose:` line. If missing, dispatch a new PLAN task saying so.

Run steps 3–6 for each batch file, in order.

### 3. Implement

1. `BATCH_BASE` = HEAD. Dispatch the implementer with the **IMPLEMENT** brief.
2. On wake, report to the user, then follow its `Status:` line:
   - `BLOCKED — DECISION REQUIRED`: this is a design question. Dispatch a new PLAN task with the question and evidence, then continue with the updated batch file. It counts as a correction round.
   - `IMPLEMENTATION INCOMPLETE`: correction round.
   - `READY FOR ARCHITECT REVIEW`: check the tree.
3. Tree check. All must hold, otherwise it is a correction round:
   - The work is committed: HEAD differs from `BATCH_BASE`, and in a correction round also from the previous `CANDIDATE`.
   - `git status --porcelain --untracked-files=all` shows nothing beyond `BASELINE`, the handoff folder and test caches.
   - No path containing `tdd_scratch` appears in that status or in `git diff --name-only BASE HEAD`.
   - No `docs/agent-handoffs/` path appears in `git diff --name-only BASE HEAD`.

### 4. Test

1. `CANDIDATE` = HEAD.
2. Run every command under `## Test commands` exactly as written, one at a time, from the project root, adding only `; echo "exit=$?"` after it so the exit code is printed. Run all of them even if one fails. Record each command, its exit code and `CANDIDATE`. A command that times out or prints no exit code has not passed.
3. Tell the user the commands and exit codes.
4. Any non-zero exit: correction round. If a command cannot run for an environment reason (missing tool, network, credentials), stop and tell the user instead.
5. Never edit anything to make a test pass.

`Risk: mechanical`: skip step 5. Anything else is reviewed.

### 5. Review (fresh reviewer every time)

1. Take a snapshot. Dispatch the reviewer with the **REVIEW** brief. Never include the implementer's report, summary, claims, thread id or commit messages.
2. On wake, take a snapshot. If HEAD, status, diff hash or any handoff hash changed, the review is void: stop, show the difference and revert nothing.
3. Report the findings to the user.

### 6. Accept (new architect task)

1. Take a snapshot. Dispatch a **new** architect task with the **ACCEPT** brief.
2. On wake, take a snapshot. HEAD must still equal `CANDIDATE` and only the handoff folder may have changed. Otherwise stop.
3. Follow the verdict:
   - `PASS`: the batch is done.
   - `CHANGES REQUIRED`: correction round with the fix brief it wrote.
   - `BLOCKED`: report what is missing and stop.

### Correction rounds

Each round is a new implementer task with the **CORRECTION** brief, followed by the tree check, step 4, step 5 (unless mechanical) and step 6.

Count rounds per batch; test failures count. Stop, report and ask the user when either:
- three correction rounds have been used and another is needed, or
- the same fix has failed twice: the same test or finding is still failing after two rounds aimed at it.

Never waive a failing test or finding to stay under the limit.

### 7. Finish

If there was more than one batch: run every batch's test commands again at the final HEAD, then dispatch one new architect task with the ACCEPT brief and `Job: FINAL INTEGRATION ACCEPT` over `BASE..HEAD`.

Final message: delivered behavior; commit range; each test command and exit code; the architect's verdict; limitations (including a skipped review and any existing uncommitted changes); child thread links. State that nothing was pushed and that the handoff files are left uncommitted.

### If the user changes something mid-run

- Changed requirements: `task_cancel` the affected tasks and get a new architect plan (PLAN brief with the amendment word for word).
- A small correction: send it to the implementer. It does not count toward the limit.
- Stop or cancel: `task_cancel` running tasks and report where things stand.

## Briefs

Every brief is self-contained. Copy the template, fill every field and add no opinion of your own. A brief holds only the template's lines: no extra instructions, warnings, explanations or scope changes. If a failing test seems to need something outside the plan, send the failure as it is; the implementer escalates.

- `BASELINE` is only what step 1 recorded. Handoff files written later are not part of it.
- "Approved plan changes" are only the user's later amendments and the revisions the architect listed under `Plan changes:`. A requirement learned from a failing test is not one.

```
delegate_task(mode: "async",
  title: "<role> · <task> · <round>",
  interactionMode: <from the table>,
  target: {providerInstanceId: <…>, model: <…>, options: <…>},
  task: <brief>)
```

Leave `isolation` and `runtimeMode` unset.

**PLAN**

```
Read <SKILL_DIR>/roles/architect.md and follow it. Load no other role file or workflow skill.
Job: PLAN
Project: <repository root>
Handoff folder: docs/agent-handoffs/<task>/
Baseline: <BASE>. Existing uncommitted changes: <BASELINE or none>

The user's request, word for word:
<<<
<REQUEST>
>>>
Later amendments, questions and answers, word for word: <or none>
Implementer escalation, word for word (question, evidence, unknowns): <or none>
If batch files already exist in the handoff folder, revise them in place and list what changed.

Explorers you may delegate to (only these). Their role file: <SKILL_DIR>/roles/explorer.md
- providerInstanceId opencode, model opencode-go/deepseek-v4.1-flash, options {"variant":"low"}, interactionMode plan
- for cross-file tracing: same, with options {"variant":"t3:default"}
```

**IMPLEMENT**

```
Read <SKILL_DIR>/roles/implementer.md and follow it. Load no other role file or workflow skill. Do not delegate.
Job: IMPLEMENT
Project: <repository root>
Approved brief: docs/agent-handoffs/<task>/<batch file>
Baseline: <BASE>. Existing uncommitted changes, leave them alone: <BASELINE or none>

The user's request, word for word:
<<<
<REQUEST>
>>>
Later amendments, word for word: <or none>
```

**CORRECTION**

```
Read <SKILL_DIR>/roles/implementer.md and follow it. Load no other role file or workflow skill. Do not delegate.
Job: CORRECTION, round <n> of 3
Project: <repository root>
Approved brief: docs/agent-handoffs/<task>/<batch file>
Fix brief: <fix file, or none>
Failing tests: <each command, exit code and the relevant end of its output, or none>
Tree check problem: <what was found, or none>
Baseline: <BASE>. Existing uncommitted changes, leave them alone: <BASELINE or none>

The user's request, word for word:
<<<
<REQUEST>
>>>
Later amendments, word for word: <or none>
```

**REVIEW**

```
Read <SKILL_DIR>/roles/reviewer.md and follow it. Load no other role file or workflow skill. Do not delegate.
Job: REVIEW
Project: <repository root>
Acceptance criteria: docs/agent-handoffs/<task>/<batch file>
Commit range: <BASE>..<CANDIDATE>
Approved plan changes since the first plan: <user amendments and the architect's listed revisions, or none>

The user's request, word for word:
<<<
<REQUEST>
>>>

Test results, run by the main chat at <CANDIDATE>:
- `<command>` → exit <code>
```

**ACCEPT**

```
Read <SKILL_DIR>/roles/architect.md and follow it. Load no other role file or workflow skill.
Job: ACCEPT
Project: <repository root>
Handoff folder: docs/agent-handoffs/<task>/
Plan: <batch file(s)>
Commit range: <BASE>..<CANDIDATE>
Correction rounds used: <n>

The user's request, word for word:
<<<
<REQUEST>
>>>
Later amendments, word for word: <or none>

Test results, run by the main chat at <CANDIDATE>:
- `<command>` → exit <code>
Implementer reports and caveats: read thread(s) <implementer child thread ids> with t3_thread_read
Review: read thread <reviewer child thread id> with t3_thread_read, or "skipped (mechanical)"

Explorers you may delegate to (only these). Their role file: <SKILL_DIR>/roles/explorer.md
- providerInstanceId opencode, model opencode-go/deepseek-v4.1-flash, options {"variant":"low"}, interactionMode plan
- for cross-file tracing: same, with options {"variant":"t3:default"}
```
