---
name: subtractive-code-review
description: "Review a completed task diff after implementation for evidence-backed deletion or simplification while preserving required behavior, repository contracts, and verification. Use when the primary goal is to find AI-generated overimplementation, residual edits, duplicated capability, speculative abstractions, unnecessary defensive code, or scope creep. Avoid for implementation planning, general correctness, security, performance, architecture, or repository-wide cleanup reviews."
---

# Subtractive Code Review

Find task-introduced code that can be removed or simplified without changing required behavior. Treat this as a subtractive review, not a redesign.

Correctness takes priority over reducing the patch. Do not remove required behavior, validation, error handling, security controls, compatibility, tests, or repository contracts merely to make the diff smaller.

## Choose The Review Mode

Respect the requested outcome:

- For a review-only request, report candidates and evidence without editing files.
- For a request to reduce or fix the diff, apply only reductions supported by the evidence defined below and verify the result.

Do not infer permission to edit from a request that asks only for findings or review.

## Establish What Must Remain

Before identifying reductions, determine:

- the behavior the task must provide
- the bug or requirement being addressed
- relevant repository and compatibility contracts
- the tests or checks that establish correctness

Treat these as protected unless evidence shows that a task-introduced element is unnecessary. Do not remove behavior merely because a different implementation would also work.

If the required behavior or task diff cannot be established, keep that uncertainty visible and limit the result to supported observations.

## Limit The Review Scope

Review code introduced or modified by the current task. Do not turn pre-existing technical debt or nearby cleanup into review scope.

Use pre-existing code as evidence and modify it only when an authorized reduction must restore or reuse it. Ignore generated output unless its generating source is part of the task.

## Identify Candidates

Look for task-introduced:

- residual state, branches, helpers, conversions, debugging, or workarounds from abandoned paths
- capability that duplicates a semantically equivalent repository implementation
- wrappers, interfaces, factories, adapters, generic helpers, or configuration layers without a repository requirement or multiple concrete current uses
- cleanup, renames, formatting, refactors, dependencies, or configuration unrelated to the task
- behavior or extension points serving only hypothetical requirements
- defensive branches whose failure state is excluded by an established invariant
- comments that add no information beyond the code

Confirm semantic equivalence before treating reuse as a reduction. Do not remove defensive code when the relevant invariant is uncertain. Do not replace a dependency merely to lower the dependency count when the replacement would be larger, less reliable, or outside the task.

## Classify Supported Candidates

Classify only reduction candidates, not every unchanged hunk:

- **DELETE**: Remove the candidate without changing required behavior.
- **SIMPLIFY**: Preserve the required behavior with less task-introduced structure.
- **DEFER**: Note a plausible reduction that lacks enough evidence to change safely.

Do not treat uncertainty as evidence for deletion. If no supported candidate exists, report that result without inventing work.

## Require Evidence

Support DELETE or SIMPLIFY with concrete evidence such as:

- no reachable use remains
- an existing implementation provides equivalent semantics
- an established invariant makes a branch unreachable
- an abstraction has no remaining purpose after its only use is inlined
- focused tests pass after the reduction
- static analysis or type checking confirms the element is unnecessary

Aesthetic preference is not evidence. Do not use "cleaner," "simpler," or "more elegant" as a standalone reason. Classify a candidate as DEFER when safe reduction depends on verification that cannot be performed.

## Reduce Without Redesigning

For a supported candidate, prefer:

1. Delete.
2. Inline or simplify.
3. Replace.

Do not introduce a new public API, dependency, configuration surface, file, or architectural layer during subtractive review unless it is necessary to preserve the existing task behavior. If a reduction appears to require redesign, classify it as DEFER instead of expanding the review.

Do not delete a regression test merely because production code becomes smaller. Remove a task-introduced test only when it covers behavior outside the task or duplicates equivalent coverage without adding meaningful evidence. Never weaken an assertion to justify a reduction.

## Apply And Verify Authorized Reductions

For an authorized reduction, apply only DELETE and SIMPLIFY candidates supported by available evidence and verification. Group independent low-risk reductions when practical, then run the narrowest relevant verification. Run broader checks when the resulting change crosses a package, module, API, or repository boundary.

After reduction, confirm that required behavior remains represented, no new scope or abstraction was introduced, no required defense was lost, no test was weakened, and every remaining production hunk has a task-related justification.

Stop when no further evidence-backed reduction remains. Do not continue reducing code merely to produce a smaller diff.

## Report The Result

Report DELETE and SIMPLIFY candidates with their evidence and, when authorized, the verification performed after applying them. Report DEFER candidates with the specific missing evidence.

If no justified reduction was found, say so directly. Leave general correctness, security, performance, architecture, and repository-wide cleanup findings to the review methods that own those responsibilities.
