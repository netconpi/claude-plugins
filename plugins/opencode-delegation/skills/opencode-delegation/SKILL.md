---
name: opencode-delegation
description: Hand well-scoped subtasks to OpenCode on this machine (default model DeepSeek V4.1 Flash 1017 via the OpenCode Go subscription, ~free) and get back only the result. Use when the user says "через opencode", "в опенкод", "отдай опенкоду", "use OpenCode", "delegate to DeepSeek", "дешёвой моделью", or when you have a mechanical or read-heavy subtask (codebase search and summary, log or doc digest, bulk edits, renames, writing tests for given functions, fixing a clearly failing test) that a fast cheap model can do while you keep the orchestration and the decisions.
---

# Delegating work to OpenCode

OpenCode runs the work on a cheap model; you only read its final answer (and verify it).
Two ways to use it:

```
direct:  you ──opencode-task start/wait──► OpenCode (DeepSeek) ──► final answer ──► you verify
judged:  you ──Agent(opencode-delegation:opencode-worker)──► judge ──opencode-task──► OpenCode
                ◄──────── verdict + evidence ─────────┘   ◄── result / follow-up rounds
```

- **Direct** (default): investigations, summaries, single-round edits you will check yourself. Cheapest: no Claude subagent.
- **Judged**: implementation with acceptance criteria where several fix-up rounds are likely. A Sonnet judge
  runs OpenCode, checks every criterion, and sends it back with concrete gaps (up to 3 follow-up rounds).

## What to delegate

- Good fit: "find every caller of X and list file:line with a one-line note", digesting long logs or docs,
  mechanical refactors and renames, boilerplate, unit tests for named functions, fixing a test with a clear error,
  data/format conversions, first drafts you will edit.
- Keep yourself: design decisions, ambiguous requirements, security-sensitive code, anything that needs the user,
  deploys, and quick reads or one-line edits (a few tool calls are cheaper than a brief).
- Do not send secrets, credentials or customer personal data: the prompt and the files it reads go to the model provider.

## Direct mode

The script is `"${CLAUDE_PLUGIN_ROOT}/scripts/opencode-task"` (not on PATH; below it is `opencode-task`).

1. Write the brief to a file in your scratchpad: goal, absolute paths of the files involved, exact commands to
   run for verification, boundaries, and the report format you want back. DeepSeek Flash is literal:
   spell out what you would leave implied for a Claude subagent.
2. Start it, then wait in the background so you are notified when it ends (no polling):
   ```bash
   RUN=$(opencode-task start --cd /abs/repo --name short-slug [--agent plan] < brief.md); echo "$RUN"
   ```
   then a separate Bash call with `run_in_background: true`:
   ```bash
   opencode-task wait <RUN> --timeout 3600
   ```
   Its output (status, usage, `--- final answer ---`) arrives in the completion notification.
   For a short task you can instead run `opencode-task wait <RUN>` in the foreground (up to 540 s per call).
3. Verify the key claim yourself (`git diff`, one test run, open the cited lines) before using or reporting it.
4. Not good enough: `opencode-task resume <RUN> < followup.md` (same session, it remembers the context),
   listing only what is wrong with evidence; then wait again. After two failed follow-ups, do it yourself
   or switch to judged mode.

## Judged mode

Spawn `Agent` with `subagent_type: "opencode-delegation:opencode-worker"`. The prompt must stand alone
(the judge and OpenCode do not see this conversation):

1. **Goal** and why it matters.
2. **Where**: absolute repo or worktree path, files and areas involved.
3. **Acceptance criteria**: numbered and checkable (commands that must pass, behavior to observe).
4. **Boundaries**: files not to touch; no commit/push/deploy unless intended.
5. **Agent/model** if not default: read-only (`plan`) for investigations; another model if needed.

`DONE` — still verify the key claim yourself. `PARTIAL` / `FAILED` — read the open issues; re-delegate with a
sharper brief, fix it yourself, or ask the user. If the subagent type is missing, spawn `general-purpose` with
"Follow the protocol in ${CLAUDE_PLUGIN_ROOT}/agents/opencode-worker.md (the script is ${CLAUDE_PLUGIN_ROOT}/scripts/opencode-task)" plus the task.

## Agents, models, safety

- `--agent build` (default) edits files and runs shell commands. OpenCode has **no OS sandbox**: the brief's
  boundaries are the only guard, so always say "no git commit/push, no deploy, no writes outside <repo>, no posting
  to external services" and check `git status` afterwards.
- `--agent plan` is read-only (edits refused by OpenCode's permissions): use it for reviews and investigations.
- Non-interactive runs auto-reject permission "asks" (e.g. reading `.env`) instead of hanging. That is intended.
- Models (OpenCode Go subscription, `opencode models` lists all): default `opencode-go/deepseek-v4.1-flash`
  (1M context, fast). Harder reasoning: `--model opencode-go/deepseek-v4-pro`; also `opencode-go/kimi-k3.1-pro`,
  `opencode-go/glm-5.4`, `opencode-go/qwen4-max`. `--variant low|high|max` (default `high`).

## Parallel work

- Read-only runs can go in parallel in the same checkout.
- Writing runs in parallel each need their own git worktree, or they overwrite each other:
  `git -C <repo> worktree add ../<repo>-<slug> -b oc/<slug>`; pass that path to `--cd`; merge after verifying.

## Commands and files

- `opencode-task start | wait | result | resume | status | log [N] | list | stop`; run with no args for usage.
- Env: `OPENCODE_TASK_MODEL`, `OPENCODE_TASK_VARIANT`, `OPENCODE_TASK_ARCHIVED=1` (hide sessions from OpenCode's list).
- `usage:` in the status shows tokens; `cost=$0` is normal on the Go subscription (it has usage quotas, not per-token billing).
  The answer may come back in Russian (OpenCode's global instructions); ask for a language in the brief if it matters.
- Runs live in `~/.cache/opencode-task/<run>/round-N/` (prompt.md, events.jsonl, last.md, stderr.log).
  Sessions are titled `claude: <name>` in OpenCode, so the user can open and watch them there.
- If `opencode` is missing or a run fails with an auth/quota error, tell the user; do not silently fall back to Claude subagents.
