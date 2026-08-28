---
name: tdd
description: Develop or change testable software behavior through small test-driven cycles. Use when implementing features, changing behavior, or fixing bugs where executable tests can provide useful feedback. Select tests for regression value, make the smallest clear implementation change, and improve structure while keeping the codebase green.
---

# Test-Driven Development

Use tests as fast feedback to evolve behavior and design in small, controlled steps.

The objective is useful confidence, not more tests.

## Observe

Before changing code:

- inspect the existing test framework, commands, conventions, and nearby tests
- identify the behavior being changed and how it can be observed through a stable interface
- inspect existing tests and other verification that may already protect it
- run the narrowest relevant tests and distinguish pre-existing failures

Discover project-specific test practices from the repository rather than assuming them.

## Decide

Maintain a short, provisional list of behaviors or risks that may need coverage. Add, remove, merge, or reorder items as understanding changes.

Choose one smallest useful item at a time.

Add a test only when it:

- protects meaningful behavior or risk
- can expose a plausible regression
- adds confidence not already provided by existing tests, types, static analysis, schemas, or other verification

Prefer tests that remain valid across behavior-preserving implementation changes.

Keep test complexity proportional to the risk it protects. Do not add tests merely to exercise code, mirror implementation structure, increase test counts, or raise coverage.

## Act

For the selected behavior, repeat **Red → Green → Refactor**.

### Red

Write one focused test and run it before implementing the behavior.

Red counts only when the failure demonstrates the missing or changed behavior.

If the test passes unexpectedly, determine whether the behavior already exists, existing verification is sufficient, or the test is ineffective.

For a bug fix, reproduce the regression with a failing test first.

### Green

Make the smallest clear production-code change that makes the new test and relevant existing tests pass.

Implement the behavior demonstrated by current tests rather than predicting future requirements.

If reaching Green requires a large speculative change, reduce the step or reconsider the selected behavior.

### Refactor

Refactor only while the relevant tests are Green.

Improve production and test structure without changing behavior. Remove duplication, improve names, simplify responsibilities, and remove unnecessary complexity when justified by the current design.

Avoid abstractions introduced only for imagined future requirements or test machinery.

Then choose the next valuable item and repeat.

## Adapt when needed

If the required behavior, API, or feasibility is genuinely unknown, use a small spike to learn, then return to TDD for production code.

If legacy structure prevents a useful test, create the smallest safe seam or characterization test needed to begin controlled change.

Characterization tests that preserve existing behavior do not require first demonstrating a missing behavior through Red.

## Validate

Before finishing, verify that:

- the intended behavior is protected by relevant tests
- each added test provides distinct regression value
- weak, redundant, or unnecessarily implementation-coupled tests were not retained
- relevant tests pass and unnecessary production or test complexity was not introduced

Leave the codebase Green.
