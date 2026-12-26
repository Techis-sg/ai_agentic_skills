# Structural patterns

Names and grouping follow [Refactoring.Guru](https://refactoring.guru/). The summaries are original wording; follow a link for the full explanation and illustrations.

| Pattern | Use when | Shape | Avoid when |
|---|---|---|---|
| [Adapter](https://refactoring.guru/design-patterns/adapter) | An existing interface does not fit the caller | Wrapper translates calls | You can change either side directly |
| [Bridge](https://refactoring.guru/design-patterns/bridge) | Two dimensions vary independently | Abstraction holds a reference to an implementation | Only one dimension varies |
| [Composite](https://refactoring.guru/design-patterns/composite) | Tree structures where parts and wholes are treated alike | Leaf and container share an interface | Data is not hierarchical |
| [Decorator](https://refactoring.guru/design-patterns/decorator) | Add behavior in combinable layers at runtime | Wrappers share the wrapped interface | Order dependence or deep stacks would confuse |
| [Facade](https://refactoring.guru/design-patterns/facade) | A subsystem is hard to use | One simple entry point | It would become a god object |
| [Flyweight](https://refactoring.guru/design-patterns/flyweight) | Huge numbers of similar objects exhaust memory | Share immutable state; pass the rest in | Memory has not been measured as a problem |
| [Proxy](https://refactoring.guru/design-patterns/proxy) | Control access: lazy load, cache, permissions, remote | Stand-in with the same interface | Hidden latency or failures would surprise callers |
