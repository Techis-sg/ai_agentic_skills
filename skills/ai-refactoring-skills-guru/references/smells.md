# Code smells: signal and remedies

Names and grouping follow [Refactoring.Guru](https://refactoring.guru/). The summaries are original wording; follow a link for the full explanation and illustrations.

## Bloaters

| Smell | Signal | Candidate refactorings |
|---|---|---|
| [Long Method](https://refactoring.guru/smells/long-method) | Needs scrolling or section comments to follow | Extract Method, Replace Temp with Query, Replace Method with Method Object, Decompose Conditional |
| [Large Class](https://refactoring.guru/smells/large-class) | Many fields and unrelated responsibilities | Extract Class, Extract Subclass, Extract Interface |
| [Primitive Obsession](https://refactoring.guru/smells/primitive-obsession) | Money, ranges or type codes held as raw strings and numbers | Replace Data Value with Object, Replace Type Code with Class, Introduce Parameter Object |
| [Long Parameter List](https://refactoring.guru/smells/long-parameter-list) | Four or more arguments, often flags | Introduce Parameter Object, Preserve Whole Object, Replace Parameter with Method Call |
| [Data Clumps](https://refactoring.guru/smells/data-clumps) | The same group of values travels together | Extract Class, Introduce Parameter Object |

## Object-Orientation Abusers

| Smell | Signal | Candidate refactorings |
|---|---|---|
| [Switch Statements](https://refactoring.guru/smells/switch-statements) | The same type switch repeats in several places | Replace Conditional with Polymorphism, Replace Type Code with State/Strategy |
| [Temporary Field](https://refactoring.guru/smells/temporary-field) | A field is set only during some operation | Extract Class, Introduce Null Object |
| [Refused Bequest](https://refactoring.guru/smells/refused-bequest) | A subclass ignores or breaks inherited members | Replace Inheritance with Delegation, Extract Superclass |
| [Alternative Classes with Different Interfaces](https://refactoring.guru/smells/alternative-classes-with-different-interfaces) | Two classes do one job under different names | Rename Method, Move Method, Extract Superclass |

## Change Preventers

| Smell | Signal | Candidate refactorings |
|---|---|---|
| [Divergent Change](https://refactoring.guru/smells/divergent-change) | One class changes for many unrelated reasons | Extract Class |
| [Shotgun Surgery](https://refactoring.guru/smells/shotgun-surgery) | One change means small edits in many classes | Move Method, Move Field, Inline Class |
| [Parallel Inheritance Hierarchies](https://refactoring.guru/smells/parallel-inheritance-hierarchies) | Adding a subclass forces another one elsewhere | Move Method, Move Field |

## Dispensables

| Smell | Signal | Candidate refactorings |
|---|---|---|
| [Comments](https://refactoring.guru/smells/comments) | Comments explain what confusing code does | Extract Variable, Extract Method, Rename Method |
| [Duplicate Code](https://refactoring.guru/smells/duplicate-code) | The same logic in two or more places | Extract Method, Pull Up Method, Form Template Method |
| [Lazy Class](https://refactoring.guru/smells/lazy-class) | A class too small to justify itself | Inline Class, Collapse Hierarchy |
| [Data Class](https://refactoring.guru/smells/data-class) | Only fields and accessors; behavior lives elsewhere | Move Method, Encapsulate Field, Encapsulate Collection |
| [Dead Code](https://refactoring.guru/smells/dead-code) | Unreachable or unused | Delete it after checking reflection, config and public API |
| [Speculative Generality](https://refactoring.guru/smells/speculative-generality) | Abstractions for needs that never came | Collapse Hierarchy, Inline Class, Remove Parameter |

## Couplers

| Smell | Signal | Candidate refactorings |
|---|---|---|
| [Feature Envy](https://refactoring.guru/smells/feature-envy) | A method uses another object's data more than its own | Move Method, Extract Method |
| [Inappropriate Intimacy](https://refactoring.guru/smells/inappropriate-intimacy) | Classes reach into each other's internals | Move Method, Hide Delegate, Change Bidirectional Association to Unidirectional |
| [Message Chains](https://refactoring.guru/smells/message-chains) | a.b().c().d() | Hide Delegate, Extract Method |
| [Middle Man](https://refactoring.guru/smells/middle-man) | A class that mostly forwards calls | Remove Middle Man |

## Other

| Smell | Signal | Candidate refactorings |
|---|---|---|
| [Incomplete Library Class](https://refactoring.guru/smells/incomplete-library-class) | A library lacks a method you need and cannot be edited | Introduce Foreign Method, Introduce Local Extension |
