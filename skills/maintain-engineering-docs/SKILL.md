---
name: maintain-engineering-docs
description: "Maintain repo-local engineering documentation as a reliable current-state knowledge system. Use when creating, standardizing, routing, reviewing, or updating product context, architecture, subsystem design, ADRs, implementation plans, development procedures, or governed terminology and glossaries. Also use when extracting durable knowledge from design discussions, reconciling documentation after significant implementation changes, completing or canceling plans, or deciding whether engineering knowledge should be documented. Do not use for user-facing guides alone, transient task notes, routine code changes with no documentation impact, or wording-only edits unrelated to governed terminology."
---

# Maintain Engineering Documentation

Keep durable engineering knowledge concise, authoritative, and distinguishable from plans and history. Store it under `<repository-root>/.engineering/` so humans and agents can recover project intent, current design, decision rationale, planned changes, and development procedures.

## Establish The Documentation Root

Use `.engineering/` as the only root for maintainer-facing engineering documentation.

```text
.engineering/
|-- index.md
|-- glossary.md
|-- product/
|-- architecture/
|-- decisions/
|-- design/
|-- plans/
|   |-- active/
|   `-- archive/
`-- development/
```

Create only the directories and documents the repository needs. Create `index.md` when setting up the documentation system, standardizing existing documentation, or maintaining more than a few documents.

Inspect existing documentation before editing. Distinguish maintainer-facing engineering knowledge, including project terminology, from user-facing guides, public product references, and user-facing glossaries by audience and purpose, not by whether the files are public. Leave user-facing documentation in its existing location.

Move engineering documentation found outside `.engineering/` into this model whenever this skill manages the repository. Move a maintainer-facing glossary to `.engineering/glossary.md` and leave user-facing glossaries with user documentation. Before moving files, map every source to a destination, identify duplicate or conflicting sources, and find incoming links. Preserve clear filenames where practical, resolve only conflicts supported by evidence, update repository links and navigation, and remove the old copy after verifying the move. If audience, authority, or conflict resolution is materially ambiguous, stop and request direction instead of guessing.

## Route Knowledge By Responsibility

| Location         | Responsibility                                                                  | Time perspective        |
| ---------------- | ------------------------------------------------------------------------------- | ----------------------- |
| `glossary.md`    | Canonical project terms, precise local meanings, scope, and intentional aliases | Current terminology     |
| `product/`       | Problems, goals, requirements, constraints, and non-goals                       | Current project intent  |
| `architecture/`  | System boundaries, major components, interactions, and system-wide constraints  | Current system          |
| `decisions/`     | Significant choices, alternatives, rationale, and consequences                  | Decision history        |
| `design/`        | Behavior, invariants, and tradeoffs of a coherent subsystem                     | Current accepted design |
| `plans/active/`  | Significant intended or in-progress changes                                     | Future or in progress   |
| `plans/archive/` | Completed or canceled plans retained for historical value                       | History                 |
| `development/`   | Reproducible setup, build, test, debug, release, and maintenance procedures     | Current procedures      |

Keep `.engineering/index.md` navigational. Link to authoritative documents without repeating their contents. Include `glossary.md` in the index only when it exists.

Code, types, tests, and configuration own recoverable implementation detail. Version control owns change history. Keep one authoritative location for each durable fact and link to it instead of copying its contents elsewhere.

## Interpret Document Metadata

Add YAML frontmatter to knowledge-bearing documents managed by this system. Omit frontmatter from the fixed-path navigational index and glossary.

```yaml
---
type: design
status: active
---
```

Use only these `type` values:

- `product`
- `architecture`
- `design`
- `adr`
- `plan`
- `development`

Use status values according to type:

- Product, architecture, design, and development: `draft`, `active`, `deprecated`, `archived`
- ADR: `proposed`, `accepted`, `rejected`, `superseded`
- Plan: `active`, `archived`, `canceled`

Use `supersedes` or `superseded-by` only when an ADR replacement relationship needs to be machine-readable. Do not add timestamps, authors, tags, related-document lists, or facts already available from version control, paths, or Markdown links without a demonstrated repository need.

Treat status as an interpretation signal:

- `draft` and `proposed` are not authoritative.
- `active` and `accepted` are authoritative within their responsibility.
- `deprecated` remains for context but is not preferred guidance.
- `archived`, `rejected`, `canceled`, and `superseded` are historical and must not guide current implementation.

## Decide What Deserves Documentation

Document information when it preserves at least one of these:

- project intent, requirements, non-goals, or enduring constraints
- system structure or cross-component behavior
- subsystem behavior or invariants that code does not make clear
- a significant choice among meaningful alternatives
- planned multi-step work whose current and desired states must remain distinct
- a recurring development procedure that must be reproducible

Do not document information merely because a change occurred. Avoid restating function signatures, class layouts, obvious control flow, generated interfaces, file listings, facts enforced clearly by types or tests, routine Git history, or raw brainstorming transcripts.

Extract durable material from discussions by looking for problems, goals, constraints, non-goals, alternatives, decisions, rationale, consequences, unresolved questions, and planned work. Route each item independently. Do not preserve the conversation as the canonical artifact.

## Govern Project Terminology

Use `.engineering/glossary.md` as the sole canonical terminology file. It governs project-specific language, not the full domain model. Keep requirements, behavior, schemas, decisions, and proposals in the documents that own them, and link to those documents instead of repeating their contents.

Create or update the glossary when a durable term is cross-cutting, project-specific, overloaded, used inconsistently, mapped across natural and code languages, or costly to misunderstand. Do not create it for self-evident general terms, local implementation names, unstable proposals, generated schema descriptions, or a simple inventory of nouns. Never create an empty glossary as a structural placeholder.

For each entry, state a useful local definition and add only the preferred spelling, avoided or obsolete aliases, relevant context, language or code-name mapping, and links that improve correct use. Keep entries alphabetized by canonical term. When one word has distinct meanings in different contexts, create context-qualified entries instead of forcing a shared definition.

Read an existing glossary before introducing, renaming, or interpreting domain terms in affected engineering documents. Do not silently normalize a mismatch until evidence shows whether it is a wording inconsistency or a real conceptual difference.

When a definition change affects requirements, architecture, design, or a significant decision, update the owning documents and preserve decision rationale where appropriate. Do not redefine the system by editing the glossary alone.

## Maintain The Documentation Lifecycle

### Before Editing

1. Inventory likely engineering documents, glossaries, metadata, indexes, and incoming links.
2. Read the canonical glossary when terminology is relevant, then read the product, architecture, design, decisions, plans, implementation, tests, and configuration needed to establish the current state.
3. Classify each new fact by audience, responsibility, and time perspective.
4. Choose among no documentation, updating an authority, creating a distinct authority, moving a misplaced document, or consolidating duplicates.
5. Make reversible assumptions only when they do not change meaning, authority, or migration scope.

### While Editing

- Keep unfinished behavior in an active plan. Do not rewrite current-state documents prematurely.
- Use a separate design document only for a subsystem that can support an independent design discussion. Avoid documents organized around individual functions or source files.
- Read [document-templates.md](references/document-templates.md) when creating or substantially restructuring a document. Do not load it for classification, auditing, or a small update.

#### Manage ADRs

- Create an ADR only when meaningful alternatives existed and the choice has enduring consequences, is costly to reverse, or is likely to prompt a future "why" question.
- Name each ADR `NNNN-kebab-case-slug.md` under `.engineering/decisions/`. Start at `0001`. For a new ADR, inspect the existing numeric prefixes immediately before creation and add one to the highest number. Use a four-digit zero-padded number and a concise lowercase ASCII slug that states the decision. Do not fill gaps or reuse numbers from removed, rejected, or superseded ADRs.
- Match the ADR title to the filename number using `# ADR-NNNN: <Decision Title>`. Do not duplicate the identifier in frontmatter. Keep the filename and number unchanged after acceptance, rejection, or supersession.
- During standardization, normalize a nonconforming ADR filename only when its identity and sequence are clear. Update every incoming link without rewriting the historical decision. Stop and request direction when numbering, ordering, or collisions cannot be resolved from evidence.
- Keep accepted ADR content historically accurate. When a decision changes, create a new ADR and mark the old one `superseded` with a replacement link.

### After Implementation Or Closure

1. Verify the implemented behavior rather than trusting the plan.
2. Update the glossary and the product, architecture, design, development, and decision records affected by the result.
3. Move a completed plan to `plans/archive/` and set `status: archived` when its historical value justifies retention. Otherwise remove it after its durable knowledge is routed elsewhere.
4. Move a canceled plan to `plans/archive/`, set `status: canceled`, and preserve the cancellation reason when it prevents repeated work or explains a durable constraint.
5. Update `.engineering/index.md` and every affected link after additions, moves, renames, or removals. Link to the glossary only while it exists.
6. Check that no obsolete copy remains and that historical documents cannot be mistaken for current guidance.

## Handle Missing Or Conflicting Evidence

Do not declare documentation current when implementation evidence is unavailable. State what was checked, what remains uncertain, and what evidence is needed.

When sources disagree, prefer the source that owns the fact only after verifying it against actual behavior. Do not silently merge incompatible requirements, select between unresolved product intentions, or discard historical rationale. Stop when resolution requires a product, architecture, or scope decision not supplied by the task.

## Finish With Verifiable Results

Before finishing, confirm:

- maintainer-facing engineering documentation is under `.engineering/`
- current, proposed, and historical knowledge remain distinguishable
- metadata matches document type, status, path, and lifecycle
- current-state claims agree with verified implementation evidence
- each fact has one authoritative location and other occurrences link to it
- index entries and repository links resolve after structural changes
- glossary terms are necessary, useful, consistently applied, and compatible with owning documents
- aliases and obsolete terms are intentional, and context-dependent meanings remain distinct
- active plans contain only ongoing work and archived plans cannot appear current
- no unnecessary document, empty glossary, or empty category was introduced

Report the documents created, updated, moved, consolidated, archived, canceled, or removed. Identify the authoritative sources established, the verification performed, and any unresolved conflicts or assumptions. Report conclusions and evidence, not hidden reasoning.
