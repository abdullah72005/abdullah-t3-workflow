---
name: abdullah-t3
description: Abdullah's architect → implementer → tests → reviewer → acceptance workflow, run natively on T3 Code from a DeepSeek main chat. Use only when the user invokes it by name with a task ($abdullah-t3 <task>), optionally with other skills for its agents. Delegated child agents must not load it; they follow their role file only.
---

# Abdullah T3 — main chat

You are the **main chat**. You coordinate and keep the user informed. You do no planning, no code edits and no review, and you give no verdict of your own. You run the test commands and the checks written here.

- `SKILL_DIR` = `/home/abdullah/projects/abdullah-t3-workflow` (edit this line if the folder moves).
- `REQUEST` = the user's task, word for word, without the `$abdullah-t3` part, and with the `$` removed from the names in `USER_SKILLS` (`$impeccable` becomes `impeccable`). Keep every other `$` exactly as written: it is part of the task, such as a PHP or shell variable.
- `USER_SKILLS` = every other skill the user named for this task, each with the path of its `SKILL.md`, or none. Naming `abdullah-skills` also names every installed skill in its "Picking skills" table. `superpowers` and `using-superpowers` mean `abdullah-skills`. Later messages can add to it.

This is an automated workflow. It overrides only the manual skills' rule against spawning and auto-advancing agents.

## The user's skills

- `USER_SKILLS` are for the agents you dispatch. **Do not follow them yourself**, even if one was loaded into this chat: your job and this file do not change. Load no other skill.
- Never put a `$` directly before a skill name in a brief. T3 would turn it into a skill invocation for that child.
- You do not choose who gets what. The architect writes `Implementer skills:` and `Reviewer skills:` in each batch file; you copy those lines into the briefs.

## Models (the only place they are set)

| Role | providerInstanceId | model | options | interactionMode |
|---|---|---|---|---|
| Main chat (this thread) | `opencode` | `opencode-go/deepseek-v4.1-flash` | `{"variant":"t3:default"}` | — |
| Architect | `claudeAgent` | `claude-opus-5-5` | `{"effort":"high"}` | `default` |
| Implementer | `opencode` | `opencode-go/deepseek-v4.1-flash` | `{"variant":"high"}` | `default` |
| Reviewer | `opencode` | `opencode-go/deepseek-v4.1-flash` | `{"variant":"high"}` | `plan` |
| Explorer | `opencode` | `opencode-go/deepseek-v4.1-flash` | `{"variant":"low"}` | `plan` |
| Explorer, cross-file tracing | `opencode` | `opencode-go/deepseek-v4.1-flash` | `{"variant":"t3:default"}` | `plan` |

Use these exact ids. No substitutes: not an `opencode/…`, `-free` or `-ultra-fast` copy, and no Haiku. If a model is unavailable, or a task fails because of its model or a usage limit, stop and tell the user. Helpers use these rows too: read-only helpers are Explorers, parallel writers are Implementers.

## Rules

- Delegate only with T3's `delegate_task`, `mode: "async"`. Never use a native subagent tool.
- After dispatching, **end your turn**. T3 wakes you with the result. No polling, no `task_status` before the wake, no sleeps or watchers, no recovery logic.
- **Launch first, talk second.** Call `delegate_task` as soon as the brief is ready, with no text announcing it: text with no tool call ends your turn, and then nothing was launched. Say a task is dispatched only after the call returned, with the link from **that** result.
- **Before you end any turn**, one of these must be true, and your last line says which: a task is still running (`Waiting on: <the link delegate_task returned for it>`); you are asking the user a question; you are giving the final report; or you are stopping, with the reason. If none is true, you are not done: make the next tool call now.
- Never call the abdullah-orchestrator MCP server's tools (`orchestrator_start`, `orchestrator_stage`, `orchestrator_status` and the rest). T3's own `orchestrator_capabilities` is a different, required tool.
- No helper scripts. Planning throwaways in the handoff folder's `spike/` are fine.
- **One run at a time.** Before you dispatch an implementer and before every heavy command, do the **Run check**. If a build, test or device run you did not start is going, do not start alongside it, wait on it or kill it: tell the user what it is and since when, and end your turn. It may be an old agent that T3 shows as finished but its provider woke again; killing only its command makes it start another.
- Never stop, kill or remove a process or container unless it is your own: its command and start time match a call you made.
- **Git is the user's call.** By default the work ends as local commits: no push, pull request, merge, tag or new branch. When the user asks for one (in the task or later), do exactly that, when they said to. Their instruction is the approval.
- No deploy, destructive Git (`reset --hard`, `checkout .`, `restore`, `clean`, force operations, stash) or production access without the user's approval.
- One writer in the shared checkout: the implementer. Parallel writers exist only inside an implementer task, in their own worktrees, when the batch file says `Writers: 2`, `3` or `4`. Only implementers edit code, even for small findings.
- Only the architect and the implementer may delegate, and only to the helpers listed in their brief.

## Keep the user informed

- After each dispatch: `role · model/effort · task · expected output`, and its link.
- After each result: outcome, next step, blockers. Give a time only if T3 reports it.
- When a result leads to another dispatch, launch it first and report the result afterwards.
- After planning: the plan (step 2).
- After implementation: what changed, how, key files, the implementer's test notes **labeled as claims**, and that verification is pending.
- After review: finding counts, and each material finding with severity, location, impact and fix.
- At the end: step 7.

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

## Run check

These list what is running in the project, by folder and by container mount:

```bash
for p in /proc/[0-9]*; do case "$(readlink $p/cwd 2>/dev/null)" in "<project root>"*) ps -o pid=,lstart=,args= -p ${p#/proc/} | cut -c1-200;; esac; done
docker ps -q | xargs -r docker inspect --format '{{.Name}} {{.State.StartedAt}} {{range .Mounts}}{{.Source}} {{end}}' | grep -F "<project root>"
```

Only a build, test or device run counts: ignore your own check, shells and tool servers. No output from the second command means no container.

## Steps

### 1. Start

1. Read this thread's model with `t3_thread_configure`, passing no `modelSelection` (read only). It must be the "Main chat" row; a missing variant means `t3:default`. Otherwise stop and tell the user. Never change it yourself.
2. Call `orchestrator_capabilities`. Every model in the table must be listed under its provider, and the provider must be able to run child tasks. If an id is missing from the short list, call it again with `search` set to that exact id; it is unavailable only if that finds nothing.
3. `git rev-parse --show-toplevel` must be the repository the request is about. If not, stop and ask the user to start the chat in that project.
4. For each `$name` or named skill in the task, find its file: `ls ~/.claude/skills/<name>/SKILL.md ~/.agents/skills/<name>/SKILL.md .claude/skills/<name>/SKILL.md .agents/skills/<name>/SKILL.md 2>/dev/null`. A `$word` with no file and no loaded skill is not a skill: leave it in the request. If the user clearly asked for a skill that has no file, tell the user and ask whether to continue without it. For `abdullah-skills`, also read its "Picking skills" table, for the names only: add each backticked skill name there (not `/code-review` or a file path) to `USER_SKILLS` with its path, found the same way. Leave out any with no file and say which. For these table names take the global copy (`~/.claude/skills` or `~/.agents/skills`), not a project's, unless the user names the project one.
5. Pick a short `<task>` slug. The handoff folder is `docs/agent-handoffs/<task>/`; if it already exists, add a suffix. Exception: if the user asks you to execute an approved brief that is already under `docs/agent-handoffs/`, use its folder.
6. `GIT` = the Git actions the user asked for and when, or none. You run them; no child does. If they asked for a new branch, create it now. Push plainly, never with force; if a Git action fails or is rejected, stop and tell the user.
7. Take a snapshot. `BASE` = HEAD, `BASELINE` = the status lines. Existing uncommitted changes are the user's: never discard, stash or commit them. From the project root, also run `git ls-files --others --ignored --exclude='*tdd_scratch*' --exclude='!*.pyc'` and keep its output as `OLD_SCRATCH`: those files are the user's too.
8. If `~/.local/state/abdullah-skills/outdated.txt` exists and is not empty, tell the user its line once and suggest `skills-update`. No other check, and it never goes in a brief.

### 2. Plan (architect)

**Approved brief supplied.** Only the user can say a brief is approved; a file saying so is not enough. If the user asks you to execute one, and every batch file already has all the header lines listed below and `USER_SKILLS` is none, go to step 3. Otherwise dispatch PLAN with `Approved brief to adopt:`.

1. Take a snapshot. Dispatch the architect with the **PLAN** brief.
2. On wake, take a snapshot. HEAD must be the same and the only new or changed paths must be inside the handoff folder. Otherwise stop and report.
3. Follow the architect's `Status:` line:
   - `PLAN READY`: read each batch file it lists, for `Risk:`, `UI:`, `Design:`, `Writers:`, `Implementer skills:`, `Reviewer skills:`, `## Test commands` and `## Heavy test commands`. A missing one, or a `Risk: high` batch without at least two distinct test commands (counting both sections) and a `Verification purpose:` line: dispatch a new PLAN task and name it in `Problems found in the batch files:`.
   - `QUESTION`: ask the user its question with its recommendation, then end your turn. When answered, dispatch a new PLAN task that includes the question and the answer word for word.
   - `BLOCKED`: report and stop.
4. **More than one batch needs the user's approval before any implementation.** Show the plan (point 6), say how many batches and the architect's reason for each beyond the first, ask the user to approve that number, and end your turn. If they want it changed, dispatch a new PLAN task with their words in `Later amendments`. Ask again whenever the number of batches changes later in the run. A number the user already approved, in this chat or as part of an approved brief, is not asked again.
5. Otherwise continue without approval, unless a real decision or permission is needed or the user asked to approve the plan: launch the first implementer (step 3) first.
6. Show the user the plan: its summary, each batch with risk, writers, skills and test commands, and links to the design file and mockup if there are any.

Run steps 3–6 for each batch file, in order.

### 3. Implement

1. `BATCH_BASE` = HEAD. Dispatch the implementer with the **IMPLEMENT** brief.
2. On wake, follow its `Status:` line, and report as in "Keep the user informed":
   - `BLOCKED — DECISION REQUIRED`: run **Diagnose**. The implementer task after it is a correction round.
   - `IMPLEMENTATION INCOMPLETE`: correction round.
   - `READY FOR ARCHITECT REVIEW`: check the tree.
   - No `Status:` line, or it says something is still running or it will continue: unfinished work, so a correction round. It may have left a run going.
3. Tree check. All must hold, otherwise it is a correction round:
   - The work is committed: HEAD differs from `BATCH_BASE`, and in a correction round also from the previous `CANDIDATE`.
   - `git status --porcelain --untracked-files=all` shows nothing beyond `BASELINE`, the handoff folder and test caches.
   - No path containing `tdd_scratch` appears in that status or in `git diff --name-only BASE HEAD`.
   - `git ls-files --others --ignored --exclude='*tdd_scratch*' --exclude='!*.pyc'`, run from the project root, prints nothing that `OLD_SCRATCH` does not hold (the global gitignore hides scratch files from `git status`).
   - No `docs/agent-handoffs/` path appears in `git diff --name-only BASE HEAD`.

### 4. Test

You run these; for the heavy ones you are the only one who does.

1. `CANDIDATE` = HEAD.
2. **Quick checks:** run every command under `## Test commands` exactly as written, one at a time, from the project root, adding only `; echo "exit=$?"` after it so the exit code is printed. Run all of them even if one fails.
3. **Heavy checks:** only when every quick check passed, run the commands under `## Heavy test commands` the same way, in the order written. If one fails and later ones depend on it (a failed build), skip those and report them as not run; otherwise run the rest.
4. Run each command in the foreground and wait for it, with your shell tool's timeout set high enough (60 minutes for a heavy one). Never put one in the background, and never wait with `sleep` loops or watcher scripts.
5. Record each command, its exit code and `CANDIDATE`. A command that times out or prints no exit code has not passed.
6. Launch the next task: a correction round on any non-zero exit, otherwise the review (step 5). Then tell the user the commands and exit codes. If a command cannot run for an environment reason (missing tool, network, credentials), stop and tell the user instead.
7. Never edit anything to make a test pass.

`Risk: mechanical`: skip step 5. Anything else is reviewed.

### 5. Review (fresh reviewer every time)

1. Take a snapshot. Dispatch the reviewer with the **REVIEW** brief. Never include the implementer's report, summary, claims, thread id or commit messages.
2. On wake, take a snapshot. If HEAD, status, diff hash or any handoff hash changed, the review is void: stop, show the difference and revert nothing.
3. Go straight on to step 6. Report the findings after the accept task is launched.

### 6. Accept (new architect task)

1. Take a snapshot. Dispatch a **new** architect task with the **ACCEPT** brief.
2. On wake, take a snapshot. HEAD must still equal `CANDIDATE` and only the handoff folder may have changed. Otherwise stop.
3. Follow the verdict:
   - `PASS`: the batch is done. Run any `GIT` action due per batch (such as a push) before starting the next one.
   - `CHANGES REQUIRED`: launch a correction round with the fix brief it wrote, then report the verdict.
   - `BLOCKED`: report what is missing and stop.

### Correction rounds

Each round is a new implementer task with the **CORRECTION** brief, followed by the tree check, step 4, step 5 (unless mechanical) and step 6.

**One cheap retry, then diagnose.** The first round for a failure goes straight to the implementer. If a round was aimed at a test, finding or tree check problem and it is still there, run **Diagnose** before the next round.

Count rounds per batch; test failures count. Stop, report and ask the user when either:
- three correction rounds have been used and another is needed, or
- the same fix has failed twice: the same test or finding is still failing after two rounds aimed at it.

Never waive a failing test or finding to stay under the limit.

### Diagnose (architect)

1. Take a snapshot. Dispatch a new architect task with the **DIAGNOSE** brief.
2. On wake, take a snapshot. HEAD must be the same and only the handoff folder may have changed. Otherwise stop.
3. Follow its `Status:` line. If it changed the number of batches, ask the user first (step 2, point 4).
   - `FIX READY`: reread the batch file if it lists plan changes, launch a correction round with its fix brief, then tell the user the cause.
   - `QUESTION`: ask the user, then end your turn. When answered, dispatch DIAGNOSE again with the question and answer.
   - `BLOCKED`: report and stop.

### 7. Finish

If there was more than one batch: run every distinct test command of all batches once at the final HEAD (as in step 4, heavy ones last), then dispatch one new architect task with the ACCEPT brief and `Job: FINAL INTEGRATION ACCEPT` over `BASE..HEAD`.

**Noticed, not fixed:** add what this run saw and left (deferred findings, problems the base already has) to `docs/agent-handoffs/noticed.md`, one line each: date, task, path, problem. Read the file first: when a new line shares its cause with older ones, tell the user and recommend fixing the cause.

After the verdict on the whole task, run any `GIT` action due at the end.

Final message: delivered behavior; commit range; each test command and exit code; the architect's verdict and its live proof line; limitations (including a skipped review and any existing uncommitted changes); **what only the user can check** (a visual check that was not done, real devices, external services, production); screenshots and mockup links; child thread links. State what was pushed or opened, or that nothing was, and that the handoff files are left uncommitted.

### If the user changes something mid-run

- Changed requirements: `task_cancel` the affected tasks and get a new architect plan (PLAN brief with the amendment word for word).
- A small correction: send it to the implementer. It does not count toward the limit.
- Stop or cancel: `task_cancel` running tasks and report where things stand.

### If the user says this workflow changed

Read `<SKILL_DIR>/SKILL.md` again in full and follow the new version. Finish the current batch with its batch file as it is. Before the next batch, if batch files not yet started lack `## Heavy test commands`, dispatch PLAN with `Problems found in the batch files: <those files> predate the current role file. Add "## Heavy test commands", move the heavy commands there, and set Writers with ownership. Change nothing else.`

## Briefs

Every brief is self-contained. Copy the template, fill every field and add no opinion of your own. A brief holds only the template's lines: no extra instructions, warnings, explanations or scope changes. If a failing test seems to need something outside the plan, send the failure as it is; the implementer escalates.

- `BASELINE` is only what step 1 recorded. Handoff files written later are not part of it.
- "Approved plan changes" are only the user's later amendments and the revisions the architect listed under `Plan changes:`. A requirement learned from a failing test is not one.
- `<… row>` means: copy providerInstanceId, model, options and interactionMode from that row of the table.
- `Skills to load` is the batch file's line for that role, each name with its path from `USER_SKILLS`.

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
Read <SKILL_DIR>/roles/architect.md and follow it. Load no other role file, and no workflow skill this brief does not name.
Job: PLAN
Project: <repository root>
Handoff folder: docs/agent-handoffs/<task>/
Baseline: <BASE>. Existing uncommitted changes: <BASELINE or none>
Approved brief to adopt: <path(s), or none>

The user's request, word for word:
<<<
<REQUEST>
>>>
Later amendments, questions and answers, word for word: <or none>
Skills the user chose: <USER_SKILLS, or none>
Problems found in the batch files: <what is missing, or none>
If batch files already exist in the handoff folder, revise them in place and list what changed.

Explorers you may delegate to (only these). Their role file: <SKILL_DIR>/roles/explorer.md
- <Explorer row>
- for cross-file tracing: <Explorer, cross-file tracing row>
```

**IMPLEMENT**

```
Read <SKILL_DIR>/roles/implementer.md and follow it. Load no other role file, and no workflow skill this brief does not name.
Job: IMPLEMENT
Project: <repository root>
Approved brief: docs/agent-handoffs/<task>/<batch file>
Baseline: <BASE>. Existing uncommitted changes, leave them alone: <BASELINE or none>

The user's request, word for word:
<<<
<REQUEST>
>>>
Later amendments, word for word: <or none>
Skills to load: <the batch file's "Implementer skills" with paths, or none>

Helpers you may delegate to (only these):
- read-only, role file <SKILL_DIR>/roles/explorer.md: <Explorer row>; for cross-file tracing: <Explorer, cross-file tracing row>
- parallel writers, role file <SKILL_DIR>/roles/implementer.md, isolation worktree: <Implementer row>
Writers allowed by the batch: <its "Writers" line>
```

**CORRECTION**

```
Read <SKILL_DIR>/roles/implementer.md and follow it. Load no other role file, and no workflow skill this brief does not name.
Job: CORRECTION, round <n> of 3
Project: <repository root>
Approved brief: docs/agent-handoffs/<task>/<batch file>
Fix brief: <fix file, or none>
Failing tests: <each command, exit code and the relevant end of its output, or none>
Tree check problem: <what was found, or none>
Previous implementer report: read thread <previous implementer child thread id> with t3_thread_read
Baseline: <BASE>. Existing uncommitted changes, leave them alone: <BASELINE or none>

The user's request, word for word:
<<<
<REQUEST>
>>>
Later amendments, word for word: <or none>
Skills to load: <the batch file's "Implementer skills" with paths, or none>

Helpers you may delegate to (only these):
- read-only, role file <SKILL_DIR>/roles/explorer.md: <Explorer row>; for cross-file tracing: <Explorer, cross-file tracing row>
Writers allowed by the batch: 1
```

**REVIEW**

```
Read <SKILL_DIR>/roles/reviewer.md and follow it. Load no other role file, and no workflow skill this brief does not name. Do not delegate.
Job: REVIEW
Project: <repository root>
Acceptance criteria: docs/agent-handoffs/<task>/<batch file>
Design: <the batch file's "Design" line, or none>
Commit range: <BASE>..<CANDIDATE>
Approved plan changes since the first plan: <user amendments and the architect's listed revisions, or none>
Skills to load: <the batch file's "Reviewer skills" with paths, or none>

The user's request, word for word:
<<<
<REQUEST>
>>>

Test results, run by the main chat at <CANDIDATE>:
- `<command>` → exit <code>
```

**ACCEPT**

```
Read <SKILL_DIR>/roles/architect.md and follow it. Load no other role file, and no workflow skill this brief does not name.
Job: ACCEPT
Project: <repository root>
Handoff folder: docs/agent-handoffs/<task>/
Plan: <batch file(s)>
Commit range: <BASE>..<CANDIDATE>
Correction rounds used: <n>
Visual check in the browser needed for: <batch files with "UI: yes", or none>

The user's request, word for word:
<<<
<REQUEST>
>>>
Later amendments, word for word: <or none>
Skills the user chose: <USER_SKILLS, or none>

Test results, run by the main chat at <CANDIDATE>:
- `<command>` → exit <code>
Implementer reports and caveats: read thread(s) <implementer child thread ids> with t3_thread_read
Review: read thread <reviewer child thread id> with t3_thread_read, or "skipped (mechanical)"

Explorers you may delegate to (only these). Their role file: <SKILL_DIR>/roles/explorer.md
- <Explorer row>
- for cross-file tracing: <Explorer, cross-file tracing row>
```

**DIAGNOSE**

```
Read <SKILL_DIR>/roles/architect.md and follow it. Load no other role file, and no workflow skill this brief does not name.
Job: DIAGNOSE
Project: <repository root>
Handoff folder: docs/agent-handoffs/<task>/
Batch: <batch file>
Commit range so far: <BASE>..<HEAD>
Correction rounds used: <n>
Implementer escalation, word for word (question, evidence, unknowns): <or none>
Still failing: <each command, exit code and the end of its output; or the finding; or the tree check problem; or none>
Implementer reports: read thread(s) <implementer child thread ids> with t3_thread_read

The user's request, word for word:
<<<
<REQUEST>
>>>
Later amendments, questions and answers, word for word: <or none>
Skills the user chose: <USER_SKILLS, or none>

Explorers you may delegate to (only these). Their role file: <SKILL_DIR>/roles/explorer.md
- <Explorer row>
- for cross-file tracing: <Explorer, cross-file tracing row>
```
