---
name: contain-code-change
description: "Keep an already-scoped implementation change in an existing codebase within its task contract by detecting unplanned growth in scope, public surfaces, abstractions, dependencies, configuration, and touched files. Use when implementing bug fixes, small features, or scoped maintenance and the primary risk is implementation drift or duplicated repository behavior. Avoid when the primary need is requirements or architecture calibration, boundary redesign, general code review, greenfield development, broad migration, mechanical change, or a fully specified routine edit."
---

# Contain Code Change

Implement the requested behavior without allowing the change to acquire unsupported scope or structure.

Correctness takes priority over containment. Preserve required behavior, validation, error handling, security controls, tests, compatibility, and repository contracts even when they make the patch larger.

## Establish The Task Contract

Before editing, identify:

- the observable behavior to add, change, or fix
- relevant existing behavior and contracts to preserve
- explicit constraints and non-goals
- the evidence that can verify the result

Treat functionality not required by this contract as out of scope unless repository evidence makes it necessary. Do not add behavior, options, or extension points merely because they may be useful later.

Resolve ambiguity from repository conventions and evidence when possible. Ask for clarification only when unresolved interpretations would materially change externally visible behavior, risk, or the task contract.

## Inspect Before Adding

Inspect the target code, nearby tests, direct callers or dependencies when relevant, and existing code that may provide equivalent behavior.

Search for applicable utilities, types, configuration, dependencies, and established patterns before creating equivalents. Reuse an existing implementation only when its semantics match the requirement and reuse does not force a broader change. Do not create a parallel implementation solely because understanding the existing one takes more effort.

## Form A Change Envelope

Before editing, form a compact expectation for:

- production files or areas to modify
- public APIs or compatibility surfaces to change
- abstractions to add
- dependencies to add
- configuration, schema, or migrations to add

Use counts or short statements where helpful. Estimate production LOC only when it can reveal unexpected growth; do not treat LOC as a target or hard limit. Keep the envelope lightweight and do not turn it into a detailed design report.

## Choose The Lowest-Cost Valid Shape

When multiple approaches satisfy the same contract, prefer this order:

1. Reuse existing behavior unchanged.
2. Modify existing behavior locally.
3. Add a local implementation.
4. Add a shared abstraction.
5. Add a dependency or architectural mechanism.

Treat this as a preference, not a constraint. Choose a later option when correctness, repository architecture, or a required contract justifies it.

Introduce a new abstraction only when repository architecture requires it, it has multiple concrete current uses, or it removes existing duplication directly involved in the task. Do not add an interface, factory, adapter, wrapper, strategy, generic helper, or extension point solely for hypothetical variation.

Add defensive behavior when input crosses a trust boundary, the current contract permits the invalid state, adjacent code establishes the same handling, or evidence demonstrates the failure mode. Do not add branches for states that established repository invariants exclude. Investigate an unclear invariant before adding or removing defensive behavior.

## Respond To Drift

Reinspect the approach before continuing when implementation requires any of these outside the change envelope:

- a public API or compatibility change
- a dependency, abstraction layer, configuration surface, schema, or migration
- more than one unplanned production file
- a new module or subsystem boundary
- behavior not present in the task contract

Search again for a narrower repository-supported path. If correctness or repository constraints justify the larger implementation, revise the envelope and continue. Ask the user only when the new evidence requires changing the task contract, not merely the implementation plan.

Keep unrelated refactors, renames, formatting, upgrades, cleanup, and documentation changes out of the task. Record nearby problems separately instead of absorbing them into the patch.

## Verify And Inspect The Diff

Run the narrowest relevant verification first, then broader checks in proportion to the affected boundary and repository requirements. Do not weaken valid tests to make the implementation pass.

Inspect only the task diff before completion. Require every meaningful production hunk to have at least one task-related justification:

- implement required behavior
- preserve a required repository contract
- fix the demonstrated root cause
- support necessary verification
- enable another justified hunk

Reconsider hunks without such a justification. Do not begin a dedicated subtractive review or broad redesign during this check.

## Complete The Task

Stop when the task contract is satisfied, relevant verification has passed or its limits are explicit, and every remaining production hunk has a task-related justification.

Report the behavior changed and verification performed. Report a change-envelope deviation only when it materially affected scope, public surfaces, dependencies, configuration, or structure.

Leave general engineering calibration, test methodology, and module-boundary design to the guidance that owns those responsibilities. Apply their conclusions without duplicating their workflows here.
