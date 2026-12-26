---
name: ai-refactoring-skills-guru
description: Detects code smells and refactors code in small, verified steps that preserve behavior, using a catalog of 23 smells and 66 techniques. Use when the user asks to refactor, clean up, simplify, restructure or review code for maintainability, mentions technical debt, long functions, duplication, nested conditionals, legacy code or large migrations, or wants to learn or be quizzed on refactoring.
license: MIT
metadata:
  version: "1.1.0"
---

# AI refactoring

Refactoring changes the structure of code without changing what it does. The value of this skill is keeping that promise while making the code easier to change.

## Pick a mode
- **Review**: report smells and a plan. Edit nothing.
- **Refactor**: change the code using the workflow below.
- **Learn**: teach a smell or technique.

If the request is ambiguous, review first.

## Gotchas: changes that look safe but alter behavior
- **Inverting a condition**: `if x > 0: run()` is not the same as `if x <= 0: return` when x can be NaN. Negate the whole condition (`not (x > 0)`).
- **Truthiness**: replacing `x is None` or `??` with a falsy check or `||` changes how 0, "" and false behave.
- **Lookup tables replacing branches**: keep the old fallback, and watch for inherited keys such as `toString` in JavaScript objects.
- **Extracting or replacing a temp**: a repeated query can run side effects, I/O or clocks more than once.
- **Merging duplicates**: near-identical blocks often differ in one constant or boundary. Diff them first.
- **Async code**: reordering or parallelizing awaits changes ordering and failure behavior.
- **Adding types or validation**: a new throw or a new default is a behavior change, not a refactoring.
- **Renaming**: search strings, config, reflection, serialized data and external callers too.

## Refactor workflow
Copy this checklist and tick it off:

```
- [ ] Read code and callers
- [ ] Safety net in place
- [ ] Smells cited
- [ ] One step, then test (repeat)
- [ ] Diff checked against Gotchas
- [ ] Report
```

1. Read the code and its callers. Note public interfaces, side effects, error behavior and ordering; these must survive.
2. Establish a safety net. Run existing tests. If there are none, write characterization tests that record current behavior, including odd behavior. If nothing can be run, say the result is unverified.
3. Identify smells with `references/smells.md`. Cite the location and the concrete cost, not just the label.
4. Choose techniques from `references/techniques.md`. Prefer the smallest one that removes the cost, and order them so each step leaves working code.
5. Apply one technique at a time and rerun tests after each. If a test fails, revert that step and take a smaller one; do not edit the test to fit.
6. Reread the whole diff against the gotchas. Fix and retest until none apply.
7. Report.

## When to read more
- Unsure what a safe step looks like: `references/examples.md`
- The change crosses a public API, service, database, or cannot land in one commit: `references/large-changes.md`
- A repeated type switch or interchangeable algorithms: the `ai-design-patterns-skills-guru` skill, if installed.

## When not to refactor
Skip it, and say why, if the code is about to be deleted or replaced, or if no safety net is possible and the risk outweighs the gain. Tolerating two similar copies is often cheaper than the wrong shared abstraction.

## Boundaries
- Keep bug fixes and features separate. If you find a bug, preserve it, tell the user and propose a separate change. A silent fix makes the diff untrustworthy.
- A smell is a hint, not a verdict. Leave stable, rarely read code alone when churn outweighs the gain.
- Follow the language's idioms. A lambda, enum or data class often beats a class hierarchy.
- Ask before changing a public API, serialized format or database schema.

## Report format
- **Smells found**: location, smell, why it matters
- **Changes**: technique per step, with its catalog link
- **Verification**: what ran and the result, or what could not be checked
- **Left alone**: deferred items and bugs noticed

## Learn mode
Explain the signal, show a short before and after in the user's language, say when not to apply it, then give one exercise and review the attempt before revealing a solution. Background: [what is refactoring](https://refactoring.guru/refactoring/what-is-refactoring), [when to refactor](https://refactoring.guru/refactoring/when), [how to refactor](https://refactoring.guru/refactoring/how-to), [catalog](https://refactoring.guru/refactoring/catalog).
