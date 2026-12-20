# Spiral Up Your Agent

Spiral Up brings together three independently usable agent skills that connect task experience, guidance improvements, and later evidence.

> Wrap up the workflow.
> Tune up the guidance.
> Follow up the handoff.

Choose a skill for the work at hand:

- [Wrap Up](skills/wrap-up/SKILL.md) closes a task by checking the final state, verifying results, and capturing useful observations about guidance and workflow.
- [Tune Up](skills/tune-up/SKILL.md) improves agent instructions and skills from accumulated cases or direct requests.
- [Follow Up](skills/follow-up/SKILL.md) picks up work left for later, including tracking observation questions, assessing earlier changes, and resuming a general handoff.

A typical loop is **Wrap Up &rightarrow; Tune Up &rightarrow; Follow Up &rightarrow; Wrap Up**.
Retain observations, improve guidance, assess the effects, and capture what the follow-up work taught us.
[Case records](#record-cases) carry that evidence from one step to the next, so each pass starts above the last.
Enter wherever the task needs it.
Each skill accepts other inputs and can finish without invoking the next skill or requiring the whole loop.

The skills' roles can overlap.
Closeout can reveal evidence about an earlier change, and a guidance review can assess that evidence directly.
To use a package that is not installed, ask the agent to read its `SKILL.md` directly.
Catalog registration and installation are separate operations.

## Wrap up the workflow

Ask Wrap Up to finish a task or prepare a handoff.
It checks the actual state, handles cleanup and relevant validation, and summarizes the outcome, remaining work, and useful observations about the guidance and workflow.
When recording is authorized, it records material observations as cases for later review.
A handoff-only request leaves unfinished implementation for the next session.

Example requests:

- "Finish this task and wrap up, focusing on validation and remaining work."
- "Prepare a handoff so I can resume this task later."

## Tune up the guidance

Ask Tune Up to improve instructions or skills, review accumulated cases, or assess an earlier change.
It can edit, add, consolidate, or remove guidance.
Before proposing new wording from cases, it checks whether the guidance available to the agent already settled the decision at issue.
A review can identify a failure while leaving its cause unknown.

Direct requests do not require prior case collection.
You can ask for a proposal before applying changes.

It places guidance in skills, your own instructions, or project documents by the scope in which it holds.
For a skill someone else maintains, it proposes changes for all its users to the maintainer rather than editing your installed copy.
Your own rules for that skill go in your instructions.

Example requests:

- "Review these cases and propose instruction improvements without applying them."
- "Create a skill for this recurring review task."
- "Assess whether the earlier guidance change helped in these later cases."

Describe the improvement's expected effect and a useful next observation so later work can assess it.
An applied change and evidence that it helped are separate outcomes.
An installation manager such as AEM is optional and can help Tune Up locate managed sources.
Installation and publication require their own authorization.

## Follow up the handoff

Ask Follow Up to revisit an observation question, assess an earlier improvement, or resume handed-off work.
It accepts handoffs, closeout summaries, and other prior work records.
It recovers the relevant context, checks the current evidence, and carries out the requested follow-up.

The follow-up procedure depends on the question or work being revisited:

- **Earlier improvements**: It checks whether the changed guidance was actually used and what happened.
  It assesses whether the evidence supports or challenges the expected effect, or leaves it uncertain.
  Without a relevant observation opportunity, it leaves the question open with a useful condition for checking again.
- **General handoffs**: It chooses a useful restart point and continues within the requested objective.
  When several lines of work are still open and the request selects none, it reports each restart point and leaves the choice to you.
  You can also ask for preparation without execution.

Example requests:

- "Find the observation questions left with this improvement and assess what these later tasks show."
- "Check whether the revised guidance reduced repeated confirmations, including any new friction."
- "Continue the task from this handoff and finish the remaining work."
- "Read this handoff and identify the restart point without making changes."

Follow-up findings can inform another guidance review and be retained during closeout.
Evaluating a change does not automatically apply another one, schedule monitoring, or invoke the other skills.
No fixed record format, evaluation score, or observation schedule is required.

## Record cases

Case records turn the loop into a spiral.
A closeout summary ends with its session, while a recorded case stays available to each later step:

- **Wrap Up** records material observations from the task.
- **Tune Up** compares the accumulated cases to justify and scope improvements.
  From useful outcomes it gathers the methods that worked, apart from the cases, and analyzes them together before deciding where any belongs.
  In a case review it shows you the cases it judges resolved, with its reasons, before it retires them.
- **Follow Up** appends later evidence to the same records.

Select cases for their evidence value, such as consequential incidents or informative patterns, rather than recording every corrected retry.
A case can preserve observations and recovery without prescribing a future lesson or promising to check a repeat task.
Each case notes the issue's severity and the agent and model involved.
Later guidance review can prioritize a severe issue even from a single case and separate model-specific behavior from general guidance problems.
Once its decision is settled, a case is deleted and leaves one row in a resolution table, keeping the active set small.

Writing records requires authorization through your request, guidance, or local configuration.
The `automatic` recording mode lets the skills record material cases and retire resolved ones without a separate request.
Without authorization, Wrap Up presents candidate entries for you to record.
The skills remain usable without a store, but each review then starts only from what you bring to it.

The default personal store is `agent-loop` under the current environment's user home.
All three skills follow the selected store's existing organization.
[Personal case store setup](docs/store-setup.md) explains recording modes, source initialization, and connecting each device to an existing store.
See [Case accumulation](skills/wrap-up/references/case-accumulation.md) for the agent's storage, evidence, and authorization procedure.

## Documentation and contributing

[Documentation](docs/README.md) introduces the setup guide and the design constraints for contributors.
See [Contributing](CONTRIBUTING.md) for development setup, document structure, validation, and submitting changes.

## License

The store setup helper and its tests are licensed under the MIT License.
The documentation, including the skills' instructions and reference documents, is licensed under CC BY 4.0.
The store templates, which are copied into each user's store, and the repository configuration are dedicated to the public domain under CC0 1.0.
[`REUSE.toml`](REUSE.toml) assigns each path its license and copyright holders, following the [REUSE](https://reuse.software/) specification, and the license texts are in [`LICENSES/`](LICENSES/).

## AI disclosure

These skills are developed with AI assistance and intended for use by AI agents.
Reviews and cause analyses may be incomplete or mistaken.
Case records retain evidence for later evaluation.
