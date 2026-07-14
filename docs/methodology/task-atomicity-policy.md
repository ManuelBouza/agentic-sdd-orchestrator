# Task Atomicity Policy

## Purpose of Task Atomicity

Task atomicity keeps SDD work small, focused, and independently verifiable. An atomic task gives an AI agent enough bounded context to execute one coherent outcome while allowing the Reviewer Agent to assess that outcome without reconstructing unrelated work.

Atomic tasks reduce ambiguity, limit the impact of rework, make handoffs clearer, and preserve reliable verification throughout the delivery process.

## Criteria for a Valid Task

A valid task must:

- State one clear, observable outcome.
- Have a bounded scope that can be understood from the task context alone.
- Define acceptance criteria that are directly relevant to that outcome.
- Be executable by one SDD Agent without requiring unrelated work to be completed first.
- Be reviewable by one Reviewer Agent as a single unit of technical judgment.
- Identify any prerequisite tasks or external blockers explicitly.

## Signals That Require Task Splitting

A task must be split when one or more of the following signals are present:

- It contains multiple independent outcomes or acceptance criteria that can be satisfied separately.
- It requires changes across unrelated responsibilities or areas of concern.
- It cannot be verified with a focused set of checks tied to one outcome.
- It mixes discovery, decision-making, execution, and review into one assignment.
- It requires an agent to retain more context than is necessary for one coherent change.
- A failure or review finding in one part would require reworking unrelated parts.
- It depends on unresolved decisions that should be made before technical execution begins.

## Relationship Between Tasks and TDD

Each atomic task should support one focused TDD cycle. The task defines the behavior or outcome to establish; the SDD Agent uses that boundary to guide technical execution and verification; and the Reviewer Agent evaluates the resulting work against the same boundary.

When a task requires several independent behaviors to be established, those behaviors should be divided into separate tasks so that each can be developed, verified, reviewed, and reworked independently.

## Recommended Task Size Limits

An atomic task should normally:

- Deliver one user-visible behavior, one bounded rule, or one focused maintenance outcome.
- Have acceptance criteria that can be evaluated together in a single review decision.
- Require one primary execution-and-review cycle.
- Limit dependencies to prerequisites that are already completed or explicitly identified.
- Be small enough that a review finding can be corrected without reopening unrelated work.

If a task exceeds any of these limits, it should be divided by outcome, dependency, or independently verifiable behavior.

## Task Anti-Pattern Examples

- "Implement the entire feature" without a single defined outcome or bounded acceptance criteria.
- "Build, verify, and approve the change" because it combines execution with independent review.
- "Investigate the issue and implement the best solution" when the investigation may produce an unresolved decision.
- "Update all related behavior" when the related behavior has not been separated into independently verifiable outcomes.
- "Refactor the area and add the requested behavior" when the refactor and the behavior change can be reviewed independently.
- A task whose success can only be determined after several unrelated changes are complete.
