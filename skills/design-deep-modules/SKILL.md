---
name: design-deep-modules
description: Design or assess software module boundaries by comparing caller knowledge with the cohesive decisions hidden behind the interface. Use for module, API, or package boundary decisions; repeated caller choreography; leaked implementation knowledge; pass-through layers; or deciding whether to preserve, deepen, merge, split, or delay a boundary. Avoid for local changes without a boundary concern, deployment topology alone, general review, or abstractions justified only by hypothetical future use.
---

# Design Deep Modules

Design boundaries that let callers depend on a low-burden, stable contract while cohesive, change-prone decisions remain inside the module.

Reduce the knowledge and coordination required of callers. Do not optimize for fewer public symbols, smaller files, more layers, or more interfaces.

## Model Module Depth

Treat the interface as everything a caller must know to use the module correctly, including:

- operations, data, configuration, and events
- preconditions, failure semantics, side effects, and consistency guarantees
- ordering, lifecycle, ownership, cleanup, and compatibility expectations
- internal concepts or call sequences callers must reconstruct

Treat cohesive rules, workflows, algorithms, state transitions, integration differences, validation, recovery, and external-effect handling as hidden knowledge when the module owns them.

A module is deep when a low-burden interface hides substantial cohesive knowledge. Require both:

- a small interface is not evidence of depth when unrelated responsibilities accumulate behind it
- a large implementation is not evidence that the boundary should be split

Keep consequences visible when callers must reason about them, even when their mechanics are hidden. Generalize only from current callers, repeated use, or a demonstrated change axis.

Apply this model within a process, package, library, plugin, or service. Do not use it alone to justify distribution or independent deployment.

## Observe The Boundary

Identify the candidate boundary, its callers, supported workflows, public entry points, and compatibility surfaces. Inspect exports, call sites, dependency direction, tests, documentation, and history only as needed to answer the boundary question. Separate observed behavior from assumptions; names and file layout do not establish a contract by themselves.

For representative callers, record what they must know and coordinate, including informal contract knowledge. For the module, record the decisions it owns or should own. Group decisions that change for the same reason and separate those with independent change axes.

Ask:

- What should callers be able to forget after crossing this boundary?
- Does the interface express caller intent or expose implementation steps?
- Do callers repeat sequencing, branching, validation, mapping, retries, transactions, cache invalidation, or cleanup?
- Do framework, transport, persistence, UI, or vendor concepts leak into policy that should outlive them?

## Decide The Boundary Move

Choose one primary move. Combine moves only when evidence shows distinct boundary problems.

- **`preserve`**
  - **Choose when:** Existing complexity protects a contract, policy, dependency direction, external-effect seam, compatibility promise, diagnostics, or recovery behavior.
  - **Required result:** Keep the protected knowledge and explain how the boundary lowers caller burden.
- **`deepen`**
  - **Choose when:** Callers reconstruct workflow or internal decisions, the public surface changes with implementation details, or infrastructure knowledge leaks outward.
  - **Required result:** Move cohesive knowledge inward and expose caller-intent operations with explicit consequences.
- **`merge`**
  - **Choose when:** A layer, wrapper, service, or interface passes through calls without owning a distinct abstraction or contract.
  - **Required result:** Remove ceremony while preserving real translation, policy, or compatibility behavior.
- **`split`**
  - **Choose when:** Internals contain unrelated change axes, conflicting ownership, or independently evolving policies.
  - **Required result:** Create cohesive boundaries without transferring internal orchestration to callers.
- **`delay`**
  - **Choose when:** A caller need, alternative implementation, change axis, or stable contract is not demonstrated.
  - **Required result:** Keep the current design focused and identify the evidence that would justify reconsideration.

Do not choose a move from file size, layer naming, a preferred pattern, or hypothetical variation. A change must reduce caller knowledge, protect a real decision, or separate independently changing knowledge.

## Act On The Decision

Define the resulting boundary in terms of:

- callers and caller-intent operations
- visible preconditions, outcomes, errors, side effects, and consistency guarantees
- hidden decisions and internal responsibilities
- boundary-owned data that avoids unnecessary framework or vendor coupling
- dependency direction, compatibility surfaces, and non-goals

Point dependencies toward stable policy and away from replaceable details. Introduce an abstraction only when it protects a real boundary, test seam, or compatibility promise.

Enforce the boundary with the strongest practical mechanism the repository already supports, such as visibility, explicit exports, package rules, dependency checks, or architecture tests. Do not add a dependency or governance layer when an existing mechanism is sufficient.

When existing callers must migrate, define the target entry point and compatibility expectations, move callers in behavior-preserving slices, and keep temporary adapters explicit and removable. Remove obsolete access paths and migration scaffolding before treating the new boundary as authoritative.

## Validate The Effect

Use evidence appropriate to the affected contract:

- compare representative callers and confirm that they know less and perform less choreography
- check that internal concepts, private imports, forbidden dependencies, and unintended exports do not cross the boundary
- confirm that a change along the intended internal change axis can preserve the public contract
- verify that callers can still observe the consequences they need for correct and safe use

If the evidence cannot distinguish shallow ceremony from protected depth, state the uncertainty or choose `delay`. Do not present an investigation target as a proven design problem.

## Keep The Scope Bounded

Apply this lens inside the primary planning, implementation, review, or refactoring task. Do not expand every touched file or dependency into an architecture review.

When the boundary decision materially affects the result, report the chosen move, caller impact, supporting evidence, contract or compatibility consequences, and relevant uncertainty. Otherwise, keep the analysis implicit and follow the primary task's requested format.
