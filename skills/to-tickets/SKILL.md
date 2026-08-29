---
name: to-tickets
description: Convert product or engineering source material into coherent implementation ticket drafts with explicit definition readiness, dependencies, blockers, and verification. Use for ticket breakdowns and approved ticket creation; not for implementation, strategy, prioritization, support tickets, or standalone research or architecture.
---

# To Tickets

Produce a tracker-neutral set of coherent, dependency-aware implementation ticket drafts in which each `Ready` ticket is verifiable and undefined work is explicit.

## Gather Context

Use supplied sources and relevant accessible project or tracker context, including comments on referenced items. Discover applicable repository and destination conventions, but explore only enough to identify reliable ticket boundaries.

Before splitting the work, identify required outcomes and constraints, established decisions, unresolved inputs or decisions, and explicit exclusions. If a required source is unavailable, state the gap and its effect instead of inferring its content.

## Define Tickets and Readiness

Prefer the smallest coherent, independently verifiable outcome that advances implementation or retires a concrete implementation risk. Prefer a narrow end-to-end slice for cross-boundary work, but use a layer-specific or enabling ticket when that work is itself the coherent outcome.

Include investigation, design, infrastructure, migration, refactoring, documentation, or other enabling work only when it advances an implementation outcome and is independently verifiable. Do not invent material product, design, architecture, policy, or scope decisions; ordinary choices supported by project conventions and available context do not block readiness.

Classify each candidate exactly once:

- `Ready`: after its dependencies are satisfied, its outcome, scope, constraints, and acceptance criteria are defined well enough to begin without resolving a material unknown.
- `Definition Blocked`: a stable outcome direction and scope boundary are known, but an unresolved decision, input, access requirement, or discovery result prevents its outcome, constraints, or acceptance criteria from being safely defined. List every material **Readiness blocker**.
- **Unresolved, not ticketed**: no stable outcome direction or scope boundary can be stated. Report the item separately and state what is needed to define it.

Readiness describes definition quality, not scheduling or a particular implementer's capability. A `Ready` ticket may still wait on a dependency.

A bounded investigation is `Ready` only when its question, output, and completion criteria are clear and its answer can be discovered from available evidence. Work that requires a new human product, design, architecture, policy, or scope decision is not `Ready`. Treat a `Ready` investigation as a dependency of later `Ready` work only when its findings affect how to implement an already stable outcome; otherwise classify the later work using the rules above.

Record only true prerequisite work or conditions as dependencies. Use stable local keys such as `T1` and `T2` before destination identifiers exist, and expose cycles or uncertain ordering.

## Draft and Deliver Tickets

Preserve the applicable semantics below in each draft. Adapt labels and placement to established repository or destination formats instead of duplicating equivalent fields:

- **Key**: a stable local key when there are multiple tickets
- **Title**: a short, searchable description
- **Readiness**: `Ready` or `Definition Blocked`
- **Dependencies**: true prerequisites, or `None`
- **Outcome**: the completed result, or the stable direction for `Definition Blocked`
- **Acceptance criteria**: complete, observable criteria and proportionate verification for `Ready`; only stable criteria for `Definition Blocked`, omitted when none are stable
- **Readiness blockers**: required for `Definition Blocked`; omitted for `Ready`

Add sources, covered user stories, exclusions, or notes only when they improve definition or traceability. Present drafts in dependency-aware order, followed by unresolved items that could not be ticketed.

Deliver the result according to the request:

- For drafts, return the set without requiring confirmation.
- For ticket files with a clear target, write them without reconfirmation using repository conventions, or concise Markdown when none exist.
- For an external tracker, obtain one approval of the exact set unless the user already supplied or approved that content and requested its creation. Publish only to the requested destination, follow its conventions, map Readiness to an equivalent field or include it in the body, and avoid inventing metadata. Create tickets in dependency order and replace local keys with destination references when practical.

If the destination is unavailable or unresolved, return finalized drafts and state what is needed. Do not close, reprioritize, assign, or otherwise administer existing tickets unless separately requested.

## Validate the Ticket Set

Before finishing, verify that:

- every required outcome is covered, explicitly excluded, or reported as unresolved; outcomes do not overlap, and a set without unresolved items fulfills the source intent
- every ticket has a coherent boundary; each `Ready` ticket has observable, proportionate acceptance criteria, while each `Definition Blocked` ticket exposes its blockers without presenting unknowns as settled
- dependencies are true prerequisites, local references resolve, and cycles or uncertain ordering are visible
- the set contains no unsupported material decisions or invented destination metadata
