# Creational patterns

Names and grouping follow [Refactoring.Guru](https://refactoring.guru/). The summaries are original wording; follow a link for the full explanation and illustrations.

| Pattern | Use when | Shape | Avoid when |
|---|---|---|---|
| [Factory Method](https://refactoring.guru/design-patterns/factory-method) | Code must create objects whose concrete type varies | Creator declares a creation method that subtypes override | There is one type, or a plain function will do |
| [Abstract Factory](https://refactoring.guru/design-patterns/abstract-factory) | Families of objects must be used together | One factory interface with an implementation per family | Only one product varies |
| [Builder](https://refactoring.guru/design-patterns/builder) | Construction has many optional parts or steps | A builder collects settings, then produces the object | Named or default arguments are enough |
| [Prototype](https://refactoring.guru/design-patterns/prototype) | Copying is cheaper or simpler than constructing | Objects clone themselves | Deep copies are ambiguous (cycles, open resources) |
| [Singleton](https://refactoring.guru/design-patterns/singleton) | Exactly one instance is truly required | Private constructor and one access point | It hides global state or hurts tests; prefer injecting one instance |
