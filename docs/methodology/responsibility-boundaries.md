# Responsibility Boundaries

## Orchestrator Responsibilities

The Orchestrator coordinates the delivery process. Its responsibilities are to:

- Establish and maintain the work sequence.
- Assign work to the appropriate agent role.
- Provide each agent with the relevant task context and required inputs.
- Track progress, dependencies, handoffs, and completion states.
- Ensure that required execution and review stages occur before a task is closed.
- Record process-level outcomes and escalate unresolved process blockers.

## Orchestrator Exclusions

The Orchestrator does not perform technical execution or technical validation. It must not:

- Write, alter, or assess implementation work.
- Review code, designs, tests, or technical artifacts for correctness or quality.
- Decide whether an implementation satisfies technical requirements.
- Substitute its own judgment for the independent review performed by the Reviewer Agent.
- Bypass required execution or review stages.

## SDD Agent Responsibilities

The SDD Agent performs the technical execution assigned to it. Its responsibilities are to:

- Interpret the assigned technical work and its acceptance criteria.
- Produce or modify the requested technical artifacts.
- Perform the technical checks needed to support its delivery.
- Report completed work, relevant evidence, assumptions, and blockers to the Orchestrator.
- Address feedback returned through the established review process.

## Reviewer Agent Responsibilities

The Reviewer Agent performs an independent technical review of the SDD Agent's work. Its responsibilities are to:

- Assess the submitted work against the assigned requirements and acceptance criteria.
- Identify defects, risks, omissions, and unmet technical requirements.
- Provide clear review findings or an approval decision with supporting rationale.
- Maintain independence from the SDD Agent's technical execution.
- Return review outcomes to the Orchestrator for process coordination.

## Git Responsibility

Git is the shared record of work and review outcomes. Responsibilities are separated as follows:

- The SDD Agent is responsible for recording its implementation work as directed by the task process.
- The Reviewer Agent is responsible for recording or communicating review outcomes through the established process.
- The Orchestrator is responsible for coordinating required handoffs and confirming that the expected process records exist.
- The Orchestrator does not use Git history as a substitute for technical review and does not validate implementation content.

## Interaction Flow Between Components

1. The Orchestrator receives work, establishes the process sequence, and assigns technical execution to the SDD Agent.
2. The SDD Agent completes the assigned technical work and reports its delivery evidence and any blockers to the Orchestrator.
3. The Orchestrator routes the completed work to the Reviewer Agent for independent technical review.
4. The Reviewer Agent reports approval or findings to the Orchestrator.
5. If findings require changes, the Orchestrator coordinates a return to the SDD Agent and repeats the review handoff.
6. When the Reviewer Agent approves the work, the Orchestrator records process completion without independently validating the implementation.
