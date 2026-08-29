---
name: curate-engineering-docs
description: Curate repo-local maintainer-facing engineering documentation within an established documentation system. Use when durable knowledge from implementation, design, decisions, plans, terminology, or project discussions may need to be created, updated, consolidated, or retired. Do not use to create or migrate the documentation system, for user-facing documentation alone, or when a routine code change has no durable documentation impact.
---

# Curate Engineering Docs

Preserve durable engineering knowledge without recording every change. Follow the repository's existing paths, metadata, terminology, lifecycle, and authority conventions. Use `structure-engineering-docs` when the task changes the documentation system itself.

## Judge Knowledge On Three Axes

For each material fact, decide:

1. **Durability** — Will this help a future maintainer after the immediate task or conversation is gone?
2. **Authority** — Which artifact should own it?
3. **Time** — Is it current truth, proposed work, or history?

Code, types, tests, configuration, generated artifacts, and version control should own details they expose reliably. Document context that is costly or unsafe to reconstruct from those sources alone.

Distinguish these knowledge responsibilities when relevant:

- **Product intent** — problems, goals, requirements, non-goals, and enduring constraints
- **Architecture** — system boundaries, major responsibilities, and cross-component structure
- **Design** — accepted subsystem behavior, invariants, interfaces, and material tradeoffs
- **Decision rationale** — significant choices, alternatives, reasons, and consequences
- **Plans** — intended or in-progress changes kept distinct from current state
- **Development procedures** — recurring work that must be reproducible
- **Terminology** — project-specific language whose consistent meaning matters across contexts

These are responsibilities, not required directories or filenames.

## Observe

Inspect only the evidence needed to understand the affected knowledge:

- repository-local documentation conventions and likely authorities
- relevant current documents, plans, decisions, and terminology sources
- implementation, tests, types, and configuration needed to verify current behavior
- references affected by a document move, rename, archive, or removal

Do not assume a document is authoritative merely because it exists or sounds current.

## Decide And Act

Choose the smallest action that leaves the knowledge system clearer:

- **No documentation** when no durable knowledge changed.
- **Update an existing authority** when it already owns the fact.
- **Create a new authority** only for a distinct durable responsibility that existing documents cannot hold cleanly.
- **Link instead of copy** when another artifact owns the fact.
- **Retire, archive, or remove** material that no longer represents active knowledge, following repository convention.

Do not turn recoverable implementation detail, routine change history, or raw discussion into canonical documentation. Extract meaning-bearing conclusions from discussions and route each to its proper authority.

Keep current, proposed, and historical knowledge unambiguous:

- Write current-state claims only from verified current evidence.
- Keep unfinished behavior in plans or proposals rather than current-state documents.
- After implementation, verify the result and update affected current authorities.
- When work completes or is canceled, transfer durable conclusions out of transient plans or discussions. Then archive or remove the plan according to repository convention and its remaining historical value; do not leave it active.
- Preserve accepted decision rationale. Record a replacement when a significant decision changes rather than rewriting history.
- Govern terminology only when a project-specific term is durable, cross-cutting, ambiguous, inconsistent, or costly to misunderstand.
- Give each durable fact one authoritative owner; use context or links elsewhere.

## Handle Uncertainty

When sources conflict, determine which artifact should own the fact and verify current-state claims where possible. Do not invent a resolution for conflicting product intent, architecture, terminology, or historical rationale. Preserve the uncertainty, avoid destructive changes around it, and continue independent work when possible.

## Validate

Check only what the change could have affected:

- current claims agree with verified evidence
- durable facts have one clear authority
- current, proposed, and historical knowledge cannot be confused
- affected links, lifecycle markers, terminology, and repository conventions remain coherent

Report evidence gaps and unresolved conflicts that materially affect the result.
