# Case analysis

Use this procedure for accumulated cases, selected observations, and assessments of earlier improvements.
Direct change requests enter the [Common update path](update.md) without needing this analysis.
For accumulated cases, it also assesses the records themselves as products of the recording procedure.
It gathers the methods that useful outcomes show and analyzes them apart from the incidents.

## Establish the evidence

1. Resolve the selected records and their organization using [Records and storage](records.md).
   Scope the review to the user's question, selected cases, or relevant topic.
   Avoid an unrelated audit of every accessible store.
   Preserve original records and supporting material.
1. Identify what was expected, what was observed, the impact, recovery actions, and the current condition.
   Separate supported explanations from hypotheses and missing history.
   Treat a record's attribution, severity, and interpretation as claims to check against its cited evidence.
   Note each incident's severity and the agent and model that acted, assessing severity from the evidence when the record lacks it.
1. When relevant and available, identify the instruction or skill version in effect at the time, including authorized exceptions.
   Check whether the relevant guidance was in the agent's context before acting, and preserve uncertainty when the record is incomplete.
   Do not judge a past action solely against wording introduced after it occurred.
   If the applicable version is unknown, state the limit rather than reconstructing it.
1. Treat later reviews, copied summaries, and recovery updates about one incident as the same occurrence.
   Establish that relationship through existing identifiers and evidence references.
   Do not merge uncertain matches or invent occurrence counts.
   Compare separate incidents, useful outcomes, counterexamples, and observed mitigation results, distinguishing problems confined to one agent or model from those seen across them.
   Selective case collection supports comparison, not an overall failure rate or proof of a model-wide tendency.

## Assess the records

When the input includes accumulated cases, assess the records themselves as well, since a session recording within routine practice rarely sees its friction:

- **Retention**: Check whether the retention criteria in effect at the time warranted each record or follow-up, and whether it belonged in an existing record.
- **Form**: Note fields, labels, or wording that mislead later readers, such as a severity given to a useful outcome.
- **Open questions**: For an observation question that records keep adding to, name the decision it informs and the evidence that would settle it.
  Close it when further samples would not change that decision.

Carry these findings into [Choose the intervention](#choose-the-intervention) as you would findings about incidents.
There, the decision at issue belongs to the recording session or an earlier review.
The guidance to check there can be the recording guidance, templates, store guidance, or this analysis procedure.

## Choose the intervention

1. Identify where the work first diverged from the expected result, as far as the evidence allows.
   Distinguish that failure from later opportunities to catch it.
   Check what the guidance in context settled at each relevant decision.

   - If the agent acted against clear guidance, describe the departure.
     Restating the rule alone does not address a failure to follow it.
     Explain how any proposed revision would address the departure.
   - If the agent followed the guidance, check whether the prescribed action contributed to the outcome.
   - If the guidance left the decision open, unclear, or conflicting, check whether it needed to settle it clearly.
     Where such a gap or conflict matters, prefer revising or combining existing guidance before adding a rule.

   Consider tool and environment problems in each case before attributing the outcome to guidance or adherence.
   Assess cause and repeatability separately, leaving either unknown when the evidence falls short.
   For example, an explanation present in a plan may disappear from the final text.
   That omission alone establishes neither a breakdown in the model's reasoning nor a pattern across runs.

   An explicit user preference can justify a change without recurring cases.
   A causal hypothesis needs evidence appropriate to its uncertainty.
   Repeated incidents invite comparison rather than automatic rule creation.
   Weigh any change's benefit against its added reading and maintenance cost, for its intended audience and at the smallest scope that addresses the evidence.
1. Weigh severity alongside recurrence to set priority.
   A single severe incident can justify a targeted safeguard even when the cause remains unknown.
   Explain how the safeguard could prevent, catch, or limit the failure and what evidence supports that expectation.
   Low-severity friction usually warrants comparison across cases first.
   When improvements compete, address higher-severity issues first unless the user sets other priorities.
1. If an improvement is warranted, place it for the agents and models it concerns.
   A problem confined to one model may call for agent-specific guidance or a tool fix rather than shared guidance.
   Do not generalize from one model's behavior to all agents without supporting evidence.
1. Choose a supported conclusion, such as a targeted guidance change, a new rule or skill, consolidation or removal, further checks, or no change.
   A review can leave the cause unknown and recommend neither a change nor a further check.
   A further check names the decision it informs and the evidence that would settle it.
   A tool fix may be appropriate but belongs in separate work.

   For a supported improvement, pass its purpose, proposed scope, linked evidence, counterexamples, and uncertainties to the common update path.
   The conclusion does not itself authorize application.

## Learn from useful outcomes

A useful outcome shows a method that worked, so the diagnosis in [Choose the intervention](#choose-the-intervention) rarely fits it.
That diagnosis starts from a decision that went wrong.
Concluding only that no change is needed discards the method once the case is retired.
Gather the methods apart from the cases and analyze them as a set, instead of turning one observation into guidance:

1. For each useful outcome, name the method that produced it and where the method came from.
   Its origin can be the user's request or correction, existing guidance applied beyond its scope, the agent's own initiative, or a source outside the session.
   Note the conditions under which it worked and the evidence that it did.
   Treat the record's account of its own value as a claim to check, as with an incident's interpretation.
1. Add the method where the store gathers methods, as [Gather methods](records.md#gather-methods) describes.
   When an entry already describes the same method, add the new source with its origin and conditions to that entry.
   A method that holds only inside its project stays in that project's records and needs no entry.
1. Leave a gathered method without a placement while it rests on one observation, unless the user decides to place it.
   A single useful outcome shows that the method worked once under its conditions.
   Selective records do not show how often it would.
1. When the user asks, analyze the gathered methods.
   In a case review, name the methods whose support has grown enough to warrant that analysis.
1. Compare a method's sources across projects, agents, and models, and look for comparable cases where its absence had a cost.
   Check whether an existing procedure already applies it.
   A method the user had to ask for each time shows a gap in when it starts, not in how it is done.
   A method that existing guidance supplied points to that guidance's scope.
1. Conclude for each analyzed method whether it stays gathered, is already covered, or belongs in a project's documents, the user's instructions, or a skill.
   Place it as [Guidance placement](placement.md) describes, and pass a conclusion that changes guidance to the [Common update path](update.md).
   The conclusion does not itself authorize application.

## Reassess an earlier improvement

1. Connect the original cases, improvement decision, applied source version, and later observations when those references exist.
   Distinguish source application and installation from actual use of the changed guidance in the observed task.
   A repeated problem before installation is not evidence that the changed guidance failed during use.
   If exposure to the changed guidance is unknown, preserve that uncertainty.
1. Assess whether observations support the intended effect, reveal new friction, or remain inconclusive.
   Avoid attributing a result to the change when other explanations remain plausible, including a different agent or model.
   Preserve the original observation and decision.
   Append dated findings or linked assessments rather than rewriting earlier evidence to match the latest explanation.
