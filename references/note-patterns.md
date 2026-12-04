
# Note Patterns

Choose the smallest pattern that serves the reader.

These are flexible outlines, not mandatory forms. Adapt the headings and language to the topic and existing vault.

Include only sections that carry useful information; retain material caveats.

## Research Note

Use to investigate a question, compare approaches, or assess an external claim.

Suggested structure:

1. Question and motivation
2. Scope and methodology
3. Findings and evidence
4. Interpretation
5. Limitations and next steps
6. Sources

Distinguish a source's conclusion from the user's or agent's interpretation.

Describe coverage and disagreements. Do not invent an experiment or pretend an unverified claim is a finding.

## Learning Note

Use to capture an unfamiliar concept for later recall and application.

Suggested structure:

1. Problem the concept addresses
2. Explanation and mechanism
3. Concrete example
4. When to use it
5. When not to use it
6. Practical takeaway
7. Sources

Explain concepts before naming patterns as solutions.

Explain the conditions that make an example valid.

## Architecture Decision Record (ADR)

Use to record a consequential engineering decision.

Suggested structure:

1. Status and date
2. Context and decision drivers
3. Considered alternatives
4. Decision and rationale
5. Consequences and trade-offs
6. Risks and revisit criteria

Record why an alternative was rejected only if that rationale is known.

Mark decisions as proposed, accepted, superseded, or unknown as supported by the evidence.

## Work Log

Use to preserve the outcome of an engineering task.

Suggested structure:

1. Goal and baseline
2. Changes and rationale
3. Verification
4. Current status
5. Remaining work
6. References

Distinguish changes implemented from those merely discussed.

Distinguish tests passed from tests planned or not run.

Include counts or commit identifiers only if given.

## Incident Note

Use to diagnose and learn from a failure.

Suggested structure:

1. Impact and observable symptoms
2. Timeline, if relevant
3. Investigation and evidence
4. Root cause and confidence level
5. Fix or mitigation
6. Verification
7. Prevention and follow-up

Do not confuse a symptom, contributing factor, plausible hypothesis, and confirmed root cause.

## Runbook

Use to help a reader perform an operation.

Suggested structure:

1. Purpose and scope
2. Preconditions and permissions
3. Steps and expected results
4. Verification
5. Recovery or rollback
6. Escalation

Avoid guessing commands, paths, prerequisites, or expected output.

Mark environment-specific placeholders and risky operations.

State how to confirm success and how to recover if it fails.

## Example: Restore Context Before Compressing

Input:

"Use Expand–Contract. Keep old field until all instances migrate. Delete it after."

Poor note:

"Apply Expand–Contract. Preserve compatibility, then remove the legacy field."

Better note:

# Expand–Contract: Changing a Database Schema Without Breaking Old App Versions

During a rolling deployment, the old and new application versions may run at the same time. Removing a database field immediately can therefore break the older version, even if the new version has stopped using it.

Expand–Contract separates the change into three stages:

1. Add the replacement while retaining the legacy field.
2. Migrate reads and writes to the replacement.
3. Remove the legacy field only after confirming that no deployed version or other consumer still needs it.

The pattern trades a temporary period of duplicated structures and extra coordination for backward compatibility.

The exact backfill, validation, and rollback steps depend on the migration and must be designed for that project.

Why it works:

It names the problem, explains the failure mechanism, gives the sequence and precondition for removal, and states an important trade-off without asserting that any particular migration was actually performed.

## Example: Preserve Uncertainty

Input:

"Redis was unavailable at 12:00. API was slow; retrying Redis may have caused the delay, not checked. Restarted Redis, latency normal. No regression test yet."

Better note:

"At 12:00, Redis became unavailable and the API's response times increased. Redis retry behavior is a plausible contributor, but it has not been confirmed.

Restarting Redis restored normal latency. The root cause remains open; a regression test for Redis unavailability has not yet been added."

Do not turn this into a confirmed retry-loop incident, a completed code fix, or a verified prevention measure.

If the record says nothing about changes to retry configuration, say they are not documented rather than claiming no changes were made.
