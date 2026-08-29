---
name: structure-engineering-docs
description: Design, standardize, or migrate a repository's maintainer-facing engineering documentation system. Use when establishing or changing documentation roots, responsibility boundaries, lifecycle conventions, navigation, or repository-wide document organization. Do not use for ordinary content maintenance within an established system.
---

# Structure Engineering Docs

Create the smallest system that makes durable engineering knowledge easy to find, interpret, maintain, and retire.

When structural work also creates or rewrites substantive engineering content, apply `curate-engineering-docs` to those content decisions.

## Observe

Before designing or moving anything, inspect:

- existing maintainer-facing and user-facing documentation
- established roots, filenames, metadata, indexes, terminology, and authority conventions
- active plans and historical decision records
- incoming links and navigation that structural changes could break
- repository instructions, generators, validators, and CI that constrain documentation
- duplicate or conflicting documents that may claim the same authority

Classify documents by audience and responsibility rather than their current directory alone. Preserve coherent conventions unless changing them solves a demonstrated need.

## Design The System

Define only conventions that answer recurring repository needs:

- where maintainer-facing knowledge lives and how readers discover its authorities
- how product intent, architecture, subsystem design, decision rationale, plans, development procedures, and governed terminology are separated when needed
- how readers distinguish current guidance from proposals and history
- how current responsibilities are combined or split as independent authorities when needed
- how significant decisions, active plans, and project terminology are represented when they exist
- how active plans transfer durable outcomes to current authorities and become retained history or are removed after completion or cancellation
- how deprecated or superseded material is retired

Small repositories may combine responsibilities into fewer documents. Give each durable fact one authority and connect responsibilities with links instead of copies.

Paths, metadata, numbering, and naming are repository conventions, not universal truths. Reuse coherent existing conventions. When none exist and the task does not specify a system, read [default-system.md](references/default-system.md) for a starting model and adapt it to actual needs.

Use the lightest reliable combination of paths, headings, indexes, and metadata to distinguish current, proposed, and historical knowledge. Do not add metadata recoverable from those sources or from tooling. Use deterministic tooling for mechanical rules such as schema validation, link checking, generated indexes, or identifier allocation when natural-language enforcement would be fragile.

## Migrate Deliberately

When reorganizing existing documentation:

1. Map each source to its responsibility and destination; identify duplicate authorities and unresolved conflicts separately from path cleanup.
2. Find incoming links, navigation, instructions, and tooling affected by the move.
3. Preserve historical identity and meaning; rename or consolidate only for a clear system benefit.
4. Update affected links, indexes, tooling, and repository instructions.
5. Remove obsolete copies only after their destinations and references are verified.

Do not silently resolve conflicting product intent, architecture, terminology, or historical decisions during migration. Preserve the ambiguity and avoid destructive changes until evidence or task direction resolves it.

Create only categories, indexes, metadata, glossaries, and lifecycle states that have actual content or a demonstrated maintenance need. Do not move unrelated documentation merely to make the repository uniform.

## Validate

Verify that:

- every created or migrated document has a clear responsibility and intended authority
- current, proposed, and historical material are distinguishable
- completed or canceled plans do not remain active or appear to describe current guidance
- affected links, indexes, instructions, and tooling still resolve
- obsolete copies and empty scaffolding are gone where safe, without making the system more complex than needed
