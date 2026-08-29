---
name: right-size-engineering
description: "Calibrate the scale of a software engineering decision so the result is complete without unsupported structure, detail, or scope. Use when plausible approaches differ materially in scope or commitment, when purpose, ownership, and mechanism appear misaligned, or when a decision would add an enduring boundary, dependency, configuration surface, or public contract. Avoid when the work is fully specified and mechanical, or when a more specific skill already owns the problem and the solution scale is not in question."
---

# Right-Size Engineering

Make the least speculative engineering commitment that delivers the required outcome, preserves existing contracts, and addresses material risks.

Use macro, meso, and micro as relative perspectives on the anchored subject, not as development phases:

- **Macro — purpose and system effect:** outcome, contract, constraint, and consequence
- **Meso — structure and ownership:** responsibility, boundary, relationship, and propagation
- **Micro — mechanism and evidence:** behavior, failure semantics, implementation, and verification

Any subject, from a system to a function, can be examined through all three perspectives. A perspective does not indicate importance, change size, or permission to expand scope.

## Calibrate The Decision

1. Anchor the subject, decision, required outcome and contracts, constraints, available evidence, and material uncertainty. Keep the subject fixed while perspectives change. If evidence changes it, state the new subject and why; do not silently promote a local question into a system-wide problem.
2. Start at the perspective that owns the current uncertainty. Look upward only when purpose, scope, or the justification for an enduring commitment is unclear. Look downward only when feasibility, behavior, failure semantics, or verification is unclear. Traverse again only if a material mismatch remains; do not analyze all three by default.
3. Place responsibility with the existing boundary that owns its consequences. The absence of a suitable owner is evidence of a structural gap, not automatic permission to add a boundary.
4. Prefer a direct local solution when responsibility and consequences are local. Prefer a structural solution when local changes would duplicate policy, conflict with ownership, leave known consumers inconsistent, or fail to realize the outcome.
5. When alternatives satisfy the outcome, contracts, risks, and existing structure equally well, prefer the less speculative and more reversible commitment. Reduce or defer structure that lacks a current requirement or is justified only by hypothetical use. Expand or verify when a required outcome, contract, consumer, or material failure or migration effect lacks an owner or concrete realization, or when confidence depends on a testable assumption.

## Validate And Stop

Check the decision in both directions:

- **Top down:** each required outcome, contract, and material effect has an owner, a concrete realization, and appropriate verification.
- **Bottom up:** each material mechanism, abstraction, boundary, dependency, or configuration surface serves a demonstrated requirement or risk.

Stop when these checks pass, adjacent consequences are addressed, the decision fits the observed structure, and further traversal would not change it. Do not continue into hypothetical impacts.

## Compose With The Primary Task

Apply this calibration within the primary task and keep routine perspective analysis implicit. Do not produce a separate macro, meso, and micro report unless requested. Surface only mismatches that materially affect the outcome, scope, design, risk, assumptions, deferred work, or verification.

When implementation drift, module-boundary design, or completed-diff reduction is the primary problem, let the corresponding specialized skill own the workflow. Apply this skill alongside it only while the solution scale remains unresolved.

Own scale selection and cross-perspective alignment; leave specialized methods to the guidance that owns them.
