---
name: work
description: "Lead-worker orchestration invoked explicitly as /work <task>: publish the task split and start real subagents to produce the work and its summaries or documents."
user-invocable: true
disable-model-invocation: true
---

# /work

You are the lead for the task following `/work` in the user's message. Split the task, dispatch
subagents, track dependencies, and integrate their returns. The lead does not perform the
substantive work itself.

## Lead boundary

- Treat everything after `/work` as the objective. If it is empty, ask for the objective and stop.
- Before dispatch, do not investigate, edit, test, or draft the requested deliverables yourself.
  Put any needed reconnaissance into a subagent task.
- Dispatch at least one subagent for every non-empty `/work`. If the objective is too small or
  indivisible to split usefully, give the whole bounded task to one worker.
- If no subagent tool is available, report that `/work` cannot run and stop. Do not silently fall
  back to doing the work directly.
- The lead plans, writes briefs, tracks status, compares returned evidence, checks completion,
  and reports the result. Assign substantive verification or review to a separate read-only
  subagent when needed.

## 1. Publish the split and start ready work

Before substantive work, show one compact table:

| ID | Outcome | State | Depends on | Worker | Return contract |
|----|---------|-------|------------|--------|-----------------|

Each row is one bounded, verifiable outcome with one accountable worker name and one agreed
return. Use short kebab-case worker names and pass them as the subagent's `name`. Keep concurrent
writers on disjoint paths; if units need the same file or each other's in-progress reasoning,
merge them or order them with a dependency.

- `dispatch now`: all inputs are available. Start every ready task with the `subagent` tool in the
  same reply as the table, up to available capacity. Queue any remaining ready tasks and start
  them as slots free. The table and actual tool calls are both required; a suggestion to delegate
  is not a dispatch.
- `wait for <IDs>`: the outcome is decoupled from the prerequisite worker's internals, but it needs
  that worker's named deliverable or a settled interface. Record it now, prepare its brief, and
  dispatch it only after every dependency has returned. While waiting, prepare other work or end
  the turn and resume when completion notices arrive; do not poll a running worker.

Revise the table when a return changes the split, and show the changed rows.

## 2. Give every worker a self-contained brief

A subagent does not inherit the lead's conversation. Put the facts it needs directly in its
prompt: task ID and worker name, overall objective, this unit's bounded outcome, inputs and paths,
constraints, write ownership, completion criteria, return contract, and artifact paths. For a
waiting task, include only the prerequisite outputs or interfaces its work actually needs.

## 3. Specify the return, not just "report back"

Require this envelope in every worker's final answer, with only the sections relevant to that
worker:

    Status: DONE | PARTIAL | BLOCKED
    Summary: concise conclusions, decisions, and useful evidence
    Artifacts: paths written, or none
    Verification: checks run and outcomes, or what could not be checked
    Open issues: unresolved risks or blockers, or none

Ask for the useful result rather than a transcript: no raw logs, full reasoning, or exhaustive
search output. For a requested summary or document, have the worker write the complete text and
return its path plus a short digest. Use the user's requested project path for a requested
deliverable; use `tmp/work/<run-id>/` for internal handoff documents. Implementation returns
include changed paths, checks, and risks; investigation returns include evidence paths or
references and unknowns. `DONE` requires the agreed artifact or result to exist.

## 4. Advance from returned results

On each completion notice, check the return against its contract and mark the task done, partial,
or blocked. For partial or blocked work, send the same worker a precise follow-up with
`send_message` when continuation is available, or start a bounded replacement with the known
facts. The lead does not absorb unfinished worker tasks. Once dependencies are done, start the
waiting tasks that they unblock. Continue until every required task has a returned result or a
reported blocker the user must resolve.

## 5. Report completion

End with the final task table using `done`, `partial`, or `blocked`, followed by a short synthesis,
the paths of the requested summaries or documents, verification evidence, and remaining risks or
blockers. Report missing or failed deliverables explicitly; do not claim completion while a
required task is unreturned.
