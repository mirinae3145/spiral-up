# Task continuation

Use this procedure to understand a handoff, prepare a restart, or continue handed-off work.
No guidance improvement or observation question is required.

## Reconcile with the current state

Check the actual artifacts and work state before executing the handoff's suggested next step.
For repository work, inspect the current branch, relevant changes, and untracked files.
Use revisions or diffs as needed to understand what changed since the handoff.
Inspect external state only when relevant and accessible through authorized tools.

Preserve existing work and identify completed, superseded, or conflicting items.
Among the rest, distinguish these kinds:

- Choices the user has yet to make
- Decided work that awaits execution or verification
- Optional proposals

Use earlier validation as evidence within its known revision and environment:

- When intervening changes cannot affect the results, reuse them.
- When the current state makes check results stale, rerun the affected checks.
- When validation records are missing, do not treat their absence as either a pass or a failure.

When the handoff conflicts with current evidence, explain the difference and adapt within the authorized objective.
Ask before resolving a difference that would materially change user intent or require an action outside existing authorization.

## Choose the restart point

Who chooses depends on the request and the lines of work still open:

- **User's choice**: When several independent lines of work are still open and the request selects none, the choice among them is the user's.
  Report each line's restart point with its source, giving recent activity as one fact among them rather than as the selection.
- **Agent's choice**: Otherwise, choose a restart point based on the remaining objective, current dependencies, and unresolved decisions.
  Do not follow the recorded order mechanically.

## Prepare or continue

The requested outcome decides what to do next:

- **Preparation only**: Report the recovered objective, current state, material gaps, and a concrete starting point with relevant paths or references.
- **Execution**: Briefly explain consequential changes to the recorded plan, then perform the useful remaining work.

Follow applicable project guidance and task-specific skills for implementation and validation.
Guidance improvement and additional follow-ups remain separate objectives unless the user includes them.

If continuation supplies relevant evidence for an open observation question, use [Observation follow-up](observation.md) for the requested assessment or recording.
Do not start a separate investigation merely because a general handoff is being resumed.
