---
name: design-agent-skill
description: Design or revise a focused Agent Skill from recurring agent problems, workflows, or reusable procedural expertise. Use to decide whether a Skill is the right intervention, distill the behavioral change it should produce, define its scope and triggers, and author the smallest effective Skill.
---

# Design Agent Skill

Turn recurring agent problems or reusable expertise into a focused Agent Skill when a Skill is the right intervention.

The objective is to improve agent behavior, not to produce a Skill.

Focus on the smallest reusable change in behavior that is likely to matter.

## 1. Qualify

First decide whether the problem belongs in a Skill.

A Skill is a good fit when:

- the problem recurs across tasks or instances
- the agent repeatedly makes the same kind of mistake or repeats costly discovery
- reusable procedural knowledge can improve the behavior
- the knowledge generalizes beyond one concrete case
- there is a recognizable situation in which it should apply

Prefer another mechanism when it fits better:

- global instructions for behavior that should apply broadly
- project documentation for local facts and durable context
- tests, schemas, linters, or CI for deterministic enforcement
- scripts or tools for deterministic operations
- task instructions for one-off requirements
- harness or tool changes when capability is the real bottleneck

If a Skill is not the right intervention, say so and stop designing it.

## 2. Distill

Identify the behavioral delta:

- What does the agent do now?
- What should it do instead?
- What reusable knowledge explains the difference?

Prefer evidence from failed and successful trajectories, user corrections, specifications, tests, or repeated observations.

Retain only knowledge that should change future decisions.

Classify it as needed:

- **Invariant** — must remain true.
- **Heuristic** — useful default with legitimate exceptions.
- **Environment fact** — should be discovered from the current context rather than encoded as fixed policy.
- **Procedure** — ordered actions that reliably reduce uncertainty or reach the goal.
- **Deterministic operation** — stable work better implemented as code or a tool.

Match instruction strength to evidence. Do not turn a limited observation into a universal rule.

## 3. Bound

Define a coherent Skill boundary.

Specify:

- the problem class
- the intended outcome
- the cues that should activate the Skill
- important cases where it should not guide behavior

Scope around a behavioral problem, not a broad topic.

Consider splitting when parts have materially different triggers, goals, decision logic, or validation.

Consider merging when parts almost always activate together and have little independent value.

Treat the name and description as part of the routing interface.

## 4. Design

Build the smallest policy that preserves the behavioral delta.

Prefer this shape where appropriate:

**Observe → Decide → Act → Validate**

Use current environment evidence for versions, APIs, paths, configuration, existing abstractions, and similar variables.

Keep invariants strong and heuristics adaptable.

Prefer a short normal path. Add branches, recovery, examples, references, or helper scripts only when they solve a concrete recurring problem.

Use deterministic code for stable calculations, parsing, transformations, or validation when it is more reliable than repeated natural-language reasoning.

Examples should clarify a decision or boundary, not become templates the agent may copy blindly.

Keep the core Skill focused on decisions and procedure. Move large conditional material into references or executable resources.

For each substantial instruction, ask:

> What concrete mistake, wasted exploration, or wrong decision becomes more likely if this is removed?

Remove instructions without a convincing answer.

## 5. Prepare for evaluation

Define what observable improvement would justify the Skill.

At minimum identify:

- a representative case where the Skill should help
- the expected behavioral change
- how success can be observed or verified

Add negative, boundary, regression, compatibility, or retrieval cases when they are relevant to the Skill's scope or risk.

Do not claim empirical effectiveness from design quality alone.

## Authoring principles

Write the smallest Skill that preserves:

- clear applicability
- useful decision rules
- stable invariants
- environment awareness
- an adaptive procedure
- observable validation

Prefer positive operating guidance over long lists of prohibitions.

Preserve the agent's ability to reason about the current situation instead of replacing reasoning with a rigid macro.

Before finishing, verify only this:

- Is a Skill actually the right intervention?
- What exact behavior should change?
- Is the scope coherent?
- Are stable rules separated from environment-dependent facts?
- Can success be observed?
- Can anything be removed without losing the intended behavioral change?

If so, keep the Skill small and stop.
