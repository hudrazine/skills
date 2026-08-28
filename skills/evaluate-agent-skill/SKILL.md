---
name: evaluate-agent-skill
description: Evaluate an existing Agent Skill for useful behavioral improvement relative to its baseline and cost. Use to review local, generated, or third-party Skills, compare Skill-on and Skill-off behavior, diagnose why a Skill helps or fails, and decide whether to keep, revise, split, merge, or retire it.
---

# Evaluate Agent Skill

Evaluate whether an Agent Skill produces useful behavioral improvement relative to its baseline and cost.

Start with utility. Investigate interference, retrieval, compatibility, regressions, or operational risk when they are relevant to the decision.

Do not assume that a plausible, detailed, popular, or well-written Skill is useful.

## 1. Understand

Identify what behavior the Skill is intended to change.

Determine:

- the problem class
- the expected trigger
- the intended outcome
- the main procedure, decision rules, or invariants
- important assumptions or dependencies

If the intended contract is unclear, treat that as a finding rather than inventing a favorable interpretation.

## 2. Review

Perform a lightweight static review before testing.

Ask:

- Does the Skill provide procedural value beyond generic agent knowledge?
- Is its scope coherent?
- Can an agent recognize when it applies?
- Are unstable environment details encoded as fixed policy?
- Are heuristics presented with appropriate strength?
- Is the normal procedure proportionate to the problem?
- Can the result be validated?
- Does substantial content earn its context cost?

Focus on issues likely to change behavior.

If the Skill contains executable resources or requests consequential capabilities, inspect them before execution. Increase scrutiny when shell access, filesystem mutation, network access, credentials, installation, or destructive actions are involved.

Static quality is evidence about likely behavior, not proof of effectiveness.

## 3. Test

When practical, compare representative tasks with and without the Skill under the same relevant conditions.

Keep the model, harness, tools, environment, task, and success criteria as comparable as possible.

Start with a case where the Skill should have meaningful opportunity to help.

Compare:

- task success or acceptance criteria
- the decisions and actions that changed
- unnecessary work or complexity
- execution or context cost when meaningful

Use observable verification where possible.

Add deeper tests only when they matter:

- **regression** — when the Skill could override behavior that already works
- **negative or boundary** — when over-triggering is plausible
- **retrieval or distractor** — when the Skill is expected to operate in a library
- **compatibility or stale guidance** — when versions or environments may vary
- **recovery** — when fallback behavior is part of the Skill's value
- **operational risk** — when execution has meaningful consequences

Apply enough evaluation to resolve the decision at hand. Do not build a full benchmark when a smaller comparison is sufficient.

## 4. Explain

Identify the behavioral delta rather than reporting scores alone.

Ask:

- What changed because of the Skill?
- Did that change cause the improvement or failure?
- Did the Skill reduce uncertainty or unnecessary exploration?
- Did it introduce anchoring, rigidity, or needless workflow?
- Did it help the agent validate the result?
- Was the Skill ignored or selected incorrectly?
- Is the real bottleneck outside the Skill?

Use simple failure categories when useful:

- **Selection** — the Skill was not found, selected, or routed correctly.
- **Guidance** — the Skill's scope, rules, procedure, or validation were insufficient.
- **Interference** — the Skill distracted, anchored, overconstrained, or replaced a better strategy.
- **External bottleneck** — the limitation belongs primarily to the model, harness, tools, permissions, or environment.

Do not blame the Skill text for failures caused elsewhere.

## 5. Decide

Recommend one of:

- **Keep** — useful improvement with acceptable cost.
- **Revise** — the intervention is useful but its guidance or routing needs correction.
- **Split** — distinct responsibilities interfere with clarity or selection.
- **Merge** — separate Skills repeatedly act as one responsibility.
- **Retire** — no meaningful utility, obsolete guidance, duplication, or unacceptable interference.

Base the judgment on observed behavior where available.

A concise evaluation should normally communicate:

1. **Verdict**
2. **Evidence**
3. **Behavioral delta**
4. **Main problems or uncertainty**
5. **Recommended action**

Add detail only when it helps resolve the decision.

## Evaluation principles

Separate these questions when relevant:

- Does the Skill help when available?
- Can the agent select it correctly?
- Is the benefit worth its cost?
- Does it interfere with behavior that already works?

Do not require every evaluation to answer every question.

Increase evaluation depth with uncertainty, impact, scope, or interference risk.

Preserve evaluator independence: evaluate the Skill that exists before silently improving it. If revisions are proposed, distinguish the original Skill from the proposed revision.

Prefer a qualified conclusion supported by evidence over an exhaustive audit unsupported by practical need.
