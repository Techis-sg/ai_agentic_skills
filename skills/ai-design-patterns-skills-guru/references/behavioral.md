# Behavioral patterns

Names and grouping follow [Refactoring.Guru](https://refactoring.guru/). The summaries are original wording; follow a link for the full explanation and illustrations.

| Pattern | Use when | Shape | Avoid when |
|---|---|---|---|
| [Chain of Responsibility](https://refactoring.guru/design-patterns/chain-of-responsibility) | Several handlers may process a request | Each handles it or passes it on | Exactly one known handler exists |
| [Command](https://refactoring.guru/design-patterns/command) | Requests need queuing, logging or undo | Each action is an object | A function reference is enough |
| [Iterator](https://refactoring.guru/design-patterns/iterator) | Traverse a structure without exposing it | A separate traversal object | The language's iterators or generators already cover it |
| [Mediator](https://refactoring.guru/design-patterns/mediator) | Many objects talk to each other in a tangle | They talk only to a coordinator | The coordinator would absorb all logic |
| [Memento](https://refactoring.guru/design-patterns/memento) | Snapshots and restore without breaking encapsulation | The object produces an opaque state token | State is huge or holds external resources |
| [Observer](https://refactoring.guru/design-patterns/observer) | Changes must notify an open set of listeners | Subscribe and publish | Order matters or update cascades are hard to trace |
| [State](https://refactoring.guru/design-patterns/state) | Behavior depends on a mode with transitions | One object per state | Two or three trivial states |
| [Strategy](https://refactoring.guru/design-patterns/strategy) | Interchangeable algorithms | Context takes the algorithm as a dependency | One algorithm, or a lambda suffices |
| [Template Method](https://refactoring.guru/design-patterns/template-method) | Same skeleton, varying steps | Base class calls overridable steps | Composition with Strategy is cleaner |
| [Visitor](https://refactoring.guru/design-patterns/visitor) | New operations over a stable set of types | Elements accept a visitor | New element types are added often |
