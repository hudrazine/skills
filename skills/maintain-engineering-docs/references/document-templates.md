# Engineering Document Templates

Use these templates only when creating or substantially restructuring a document. Keep only the sections that help the document perform its responsibility. Replace placeholders with verified project information. Never preserve placeholder text or invent missing facts.

## Contents

- [Product Overview](#product-overview)
- [Product Requirements](#product-requirements)
- [Architecture Overview](#architecture-overview)
- [Subsystem Design](#subsystem-design)
- [Architecture Decision Record](#architecture-decision-record)
- [Implementation Plan](#implementation-plan)
- [Development Procedure](#development-procedure)
- [Glossary](#glossary)
- [Documentation Index](#documentation-index)

## Product Overview

```markdown
---
type: product
status: active
---

# Product Overview

## Problem

What user or project problem justifies this work?

## Goals

- What outcomes should the project deliver?

## Non-goals

- What is intentionally outside the project?

## Constraints

- What enduring limits shape product and engineering decisions?
```

## Product Requirements

```markdown
---
type: product
status: active
---

# Product Requirements

## Functional Requirements

- What observable capabilities are required?

## Quality Requirements

- What performance, reliability, portability, privacy, or operational qualities are required?

## Constraints

- What limits the valid solution space?
```

## Architecture Overview

```markdown
---
type: architecture
status: active
---

# Architecture Overview

## Purpose And Boundaries

What system does this document describe, and what lies outside it?

## Components

What are the major responsibilities and their owners?

## Interactions And Data Flow

How do the components collaborate at a system level?

## System Constraints

What constraints apply across components?

## Decisions

Link to relevant records under `../decisions/` without copying their rationale.
```

## Subsystem Design

```markdown
---
type: design
status: active
---

# <Subsystem> Design

## Purpose

What responsibility does this subsystem own?

## Boundaries And Interfaces

What does it accept, produce, depend on, and deliberately not own?

## Behavior And Data Flow

How does the accepted design work?

## Invariants And Failure Handling

What must remain true, and how are material failures handled?

## Tradeoffs

What accepted costs or limitations shape this design? Link to decision records where applicable.
```

## Architecture Decision Record

Filename: `NNNN-kebab-case-slug.md`. Match `NNNN` in the title to the filename. Follow the numbering and immutability rules in the skill.

Start a new record as `proposed`. Change it to `accepted` only after the decision is made.

```markdown
---
type: adr
status: proposed
---

# ADR-NNNN: <Decision Title>

## Context

What problem requires a decision?

## Decision Drivers

- What goals, requirements, or constraints determine the choice?

## Options Considered

### <Option>

- Benefits
- Costs and limitations

## Decision

What was selected?

## Rationale

Why does this option best satisfy the decision drivers?

## Consequences

- What becomes easier or harder?
- What new constraints or follow-up work result?
```

When replacing an accepted decision, create a new record and update both records where practical:

```yaml
---
type: adr
status: superseded
superseded-by: ./0017-new-decision.md
---
```

## Implementation Plan

```markdown
---
type: plan
status: active
---

# <Change> Plan

## Goal

What outcome should change?

## Current State

What verified behavior exists now?

## Proposed Changes

What is intended to change?

## Tasks

- [ ] Coherent implementation or verification step

## Completion Criteria

- What observable result proves the plan complete?
```

For a canceled plan, set `status: canceled`, move it to `plans/archive/`, and add a concise section when the reason has durable value:

```markdown
## Cancellation

Why was this work stopped, and what would justify reconsidering it?
```

## Development Procedure

```markdown
---
type: development
status: active
---

# <Procedure>

## Preconditions

- What tools, access, state, or inputs are required?

## Procedure

1. Run an exact, reproducible step.

## Verification

How can a contributor confirm success?

## Failure Handling

What common failure signals matter, and how can the contributor recover safely?
```

## Glossary

Create `.engineering/glossary.md` only when the repository has terminology worth governing. Do not add frontmatter. Keep entries alphabetized by canonical term, require a useful definition, and omit optional fields that add no information.

```markdown
# Glossary

## <Canonical Term>

A precise definition of what the term means in this project.

- Preferred: Optional canonical spelling or code-facing name
- Avoid: Optional ambiguous, obsolete, or conflicting terms
- Context: Optional scope when the meaning is context-dependent
- See: Optional links to documents that own detailed behavior
```

## Documentation Index

Keep the index navigational and include only sections that exist. Include the Terminology section only when `.engineering/glossary.md` exists.

```markdown
# Engineering Documentation

## Terminology

- [Glossary](glossary.md)

## Product

- [Product Overview](product/overview.md)

## Architecture

- [Architecture Overview](architecture/overview.md)

## Decisions

- [Architecture Decisions](decisions/)

## Design

- [Subsystem Design](design/subsystem.md)

## Active Plans

- [Current Plans](plans/active/)

## Development

- [Development Setup](development/setup.md)
```
