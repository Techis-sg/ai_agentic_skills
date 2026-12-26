---
name: ai-design-patterns-skills-guru
description: Selects, implements, reviews and teaches the 22 classic design patterns, including when not to use one. Use when the user asks how to structure or decouple code, make it extensible, swap algorithms, manage object creation or state transitions, remove a repeated type switch, names a pattern such as Factory, Singleton, Observer or Strategy, or wants to learn or be quizzed on patterns.
license: MIT
metadata:
  version: "1.1.0"
---

# AI design patterns

A pattern is a reusable shape for a recurring design problem. It costs indirection, so it has to earn its place. "No pattern needed" is a valid and frequent answer.

## Choose a pattern
1. State the problem without pattern names: what varies, what stays fixed, what hurts today.
2. Try the simplest solution first: a function, a map of functions, a language feature. Stop if it works.
3. Otherwise pick by the pressure, then read only that reference file:
   - creating objects: `references/creational.md`
   - composing objects and interfaces: `references/structural.md`
   - behavior and communication: `references/behavioral.md`
4. Compare at most two or three candidates. Recommend one and say why the others lose.

## Gotchas
- A repeated switch justifies polymorphism; a single switch usually does not.
- A map of functions is often a complete Strategy.
- A module-level instance may already be a singleton; a Singleton class adds global state.
- Synchronous observers run in the publisher's call: decide what happens when one throws, and unsubscribe to avoid leaks.
- Lazy or caching proxies need a plan for concurrency and invalidation.
- Undo needs more than Command objects: store prior state or an inverse operation.

## Example
Request: "Add PayPal to our `if method == 'card'` checkout."
If there is one branch point and each case is a single call, recommend a map from method to function. If fees, refunds and validation all switch on method, recommend Strategy with one object per method.

## Commonly confused
- **Strategy vs State**: the caller picks a strategy; states move themselves or the context between each other.
- **Adapter, Decorator, Proxy, Facade**: change an interface; add behavior; control access; simplify a subsystem.
- **Factory Method vs Abstract Factory vs Builder**: one product by subtype; a matching family; one complex object in steps.
- **Mediator vs Observer**: central coordination; open broadcast.

## Implement
Follow the project's naming and idioms. Name classes after the domain (`PriceRule`, not `ConcreteStrategyA`). Keep behavior unchanged, add tests around the seam, and show how a new variant gets added, since that is the payoff. Ask before changing public APIs.

## Output format
- **Problem**: one or two sentences
- **Recommendation**: pattern (with catalog link) or none
- **Why, and the cost**
- **Code**: in the user's language
- **Revisit if**: what would change the answer

## Review mode
Look for patterns that are misapplied or unnecessary (single implementation, Singleton as global state) as well as missing ones.

## Learn mode
Start from a concrete problem, let the learner propose a design, then introduce the pattern, show minimal code and give one exercise. For quizzes, describe a scenario and ask which pattern fits, including some where none does. Background: [what is a pattern](https://refactoring.guru/design-patterns/what-is-pattern), [criticism of patterns](https://refactoring.guru/design-patterns/criticism), [catalog](https://refactoring.guru/design-patterns/catalog), [code examples](https://refactoring.guru/design-patterns/examples).

To restructure existing code safely, use the `ai-refactoring-skills-guru` skill, if installed.
