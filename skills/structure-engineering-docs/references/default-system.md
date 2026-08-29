# Default Engineering Documentation System

Use this reference only when creating a maintainer-facing engineering documentation system from scratch or explicitly standardizing toward a recommended model. Existing coherent conventions take precedence.

## Start With Authorities, Not A Taxonomy

Use `docs/engineering/` as the default root, but create no complete directory tree up front. Grow from the authorities the repository actually needs:

```text
docs/engineering/
|-- index.md                 # only when local navigation is needed
|-- <current-authority>.md   # one or more documents named for their responsibility
|-- decisions/               # only when durable decision records exist
`-- plans/                   # active repository plans
    `-- archive/             # only retained completed or canceled plans
```

Every entry is conditional on actual content. Current authorities may own product intent, architecture, subsystem design, development procedures, or governed terminology. Combine responsibilities while one document can own them clearly. Split a document or introduce a directory only when authorities need independent ownership, readership, change cadence, lifecycle, or navigation. Do not mirror the source tree.

Use `index.md`, `README.md`, or existing navigation according to repository convention. Create a local index only when multiple authorities need an entry point, and keep it navigational rather than repeating their content.

If `docs/` is generated, reserved for publication, or constrained by tooling, choose another clear maintainer-facing root. Configure publication boundaries explicitly rather than relying on a hidden directory.

## Lifecycle Metadata

Use `status` only when paths, headings, indexes, and tooling do not make lifecycle state reliable enough. A reasonable vocabulary by responsibility is:

- descriptive documents: `draft`, `active`, `deprecated`, `archived`
- decision records: `proposed`, `accepted`, `rejected`, `superseded`
- plans: `active`, `archived`, `canceled`

Treat `draft` and `proposed` as non-authoritative; `active` and `accepted` as authoritative within their responsibility; and the remaining states as non-current guidance.

Infer document responsibility from its path, title, and navigation. Do not add a `type` field unless an existing convention or tool requires it. Omit lifecycle metadata from a navigational index or glossary unless tooling requires it, and avoid metadata without a demonstrated need.

## Plan Lifecycle

Create a repository plan only when current state, intended change, progress, or unresolved questions must survive the immediate task.

Keep verified current state, intended outcome, execution work, completion criteria, and material unresolved questions distinguishable within the plan.

Keep plans active only while work remains. On completion, verify the implemented result and transfer durable knowledge to current authorities. Archive a plan only when its execution history has future value; otherwise remove it after affected references are updated.

For canceled work, retain the reason only when it prevents repeated work or records a durable constraint. Move retained completed or canceled plans out of the active collection. When status is needed, use `archived` for completed work and `canceled` for canceled work. Neither is current guidance.

## Decision Records

Create a decision record only when meaningful alternatives existed and the rationale has durable future value. Use meaningful filenames unless ordered identifiers improve discovery; in that case, a compact default is `NNNN-kebab-case-slug.md` with monotonically increasing, never-reused identifiers.

Keep accepted records historically accurate. Represent a material change with a replacement record and link the relationship.
