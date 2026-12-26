# Refactoring techniques

Names and grouping follow [Refactoring.Guru](https://refactoring.guru/). The summaries are original wording; follow a link for the full explanation and illustrations.

Contents: Composing Methods, Moving Features between Objects, Organizing Data, Simplifying Conditional Expressions, Simplifying Method Calls, Dealing with Generalization

## Composing Methods

| Technique | Use when | Mechanics and cautions |
|---|---|---|
| [Extract Method](https://refactoring.guru/extract-method) | A fragment has its own purpose | Move it to a method named for intent; pass locals in, return results |
| [Inline Method](https://refactoring.guru/inline-method) | The body is as clear as the name | Replace calls with the body; not if overridden |
| [Extract Variable](https://refactoring.guru/extract-variable) | An expression is hard to read | Name its parts |
| [Inline Temp](https://refactoring.guru/inline-temp) | A temp only holds a simple expression | Use the expression directly |
| [Replace Temp with Query](https://refactoring.guru/replace-temp-with-query) | A computed temp blocks extraction | Make it a method; the computation must be side-effect free |
| [Split Temporary Variable](https://refactoring.guru/split-temporary-variable) | One variable serves two purposes | One variable per purpose |
| [Remove Assignments to Parameters](https://refactoring.guru/remove-assignments-to-parameters) | A parameter gets reassigned | Use a local |
| [Replace Method with Method Object](https://refactoring.guru/replace-method-with-method-object) | Tangled locals block extraction | Turn the method into a class, locals into fields |
| [Substitute Algorithm](https://refactoring.guru/substitute-algorithm) | A clearer algorithm exists | Swap it; compare outputs on edge cases |

## Moving Features between Objects

| Technique | Use when | Mechanics and cautions |
|---|---|---|
| [Move Method](https://refactoring.guru/move-method) | Used more by another class | Create it there, delegate, then drop the old one |
| [Move Field](https://refactoring.guru/move-field) | Data belongs elsewhere | Encapsulate, move, redirect access |
| [Extract Class](https://refactoring.guru/extract-class) | One class does two jobs | New class; move fields then methods |
| [Inline Class](https://refactoring.guru/inline-class) | A class does almost nothing | Fold it into its user |
| [Hide Delegate](https://refactoring.guru/hide-delegate) | Clients navigate through an object | Add a forwarding method |
| [Remove Middle Man](https://refactoring.guru/remove-middle-man) | Too many forwarding methods | Let clients call the delegate |
| [Introduce Foreign Method](https://refactoring.guru/introduce-foreign-method) | One missing method on a closed class | Helper taking the object as first argument |
| [Introduce Local Extension](https://refactoring.guru/introduce-local-extension) | Several missing methods | Subclass or wrapper |

## Organizing Data

| Technique | Use when | Mechanics and cautions |
|---|---|---|
| [Self Encapsulate Field](https://refactoring.guru/self-encapsulate-field) | Subclasses or laziness need control of access | Use accessors inside the class |
| [Replace Data Value with Object](https://refactoring.guru/replace-data-value-with-object) | A value has its own behavior | Wrap it in a class |
| [Change Value to Reference](https://refactoring.guru/change-value-to-reference) | Copies must stay in sync | Share one instance via a registry |
| [Change Reference to Value](https://refactoring.guru/change-reference-to-value) | A small shared object is awkward | Make it immutable with value equality |
| [Replace Array with Object](https://refactoring.guru/replace-array-with-object) | Positions have different meanings | Named fields |
| [Duplicate Observed Data](https://refactoring.guru/duplicate-observed-data) | Domain data lives in UI classes | Move to a domain object and sync by observer |
| [Change Unidirectional Association to Bidirectional](https://refactoring.guru/change-unidirectional-association-to-bidirectional) | Both sides need each other | Add a back link with one owner of updates |
| [Change Bidirectional Association to Unidirectional](https://refactoring.guru/change-bidirectional-association-to-unidirectional) | One direction is unused | Remove it |
| [Replace Magic Number with Symbolic Constant](https://refactoring.guru/replace-magic-number-with-symbolic-constant) | An unexplained literal | Named constant |
| [Encapsulate Field](https://refactoring.guru/encapsulate-field) | Public mutable field | Make private; add accessors |
| [Encapsulate Collection](https://refactoring.guru/encapsulate-collection) | A getter exposes a mutable collection | Return a read-only view; add and remove methods |
| [Replace Type Code with Class](https://refactoring.guru/replace-type-code-with-class) | Codes do not change behavior | Enum or value class |
| [Replace Type Code with Subclasses](https://refactoring.guru/replace-type-code-with-subclasses) | Fixed code changes behavior | One subclass per type |
| [Replace Type Code with State/Strategy](https://refactoring.guru/replace-type-code-with-state-strategy) | Type changes at runtime or subclassing is taken | Delegate to a state or strategy object |
| [Replace Subclass with Fields](https://refactoring.guru/replace-subclass-with-fields) | Subclasses differ only in constants | Fields on the parent |

## Simplifying Conditional Expressions

| Technique | Use when | Mechanics and cautions |
|---|---|---|
| [Decompose Conditional](https://refactoring.guru/decompose-conditional) | Complex if/else | Extract condition and branches into methods |
| [Consolidate Conditional Expression](https://refactoring.guru/consolidate-conditional-expression) | Several checks give one result | Combine and name; keep short-circuit order |
| [Consolidate Duplicate Conditional Fragments](https://refactoring.guru/consolidate-duplicate-conditional-fragments) | Same code in every branch | Move it outside |
| [Remove Control Flag](https://refactoring.guru/remove-control-flag) | A boolean steers a loop | break, continue or return |
| [Replace Nested Conditional with Guard Clauses](https://refactoring.guru/replace-nested-conditional-with-guard-clauses) | Deep nesting | Return early for edge cases |
| [Replace Conditional with Polymorphism](https://refactoring.guru/replace-conditional-with-polymorphism) | Branching on type | Override per subtype |
| [Introduce Null Object](https://refactoring.guru/introduce-null-object) | Repeated null checks | Object with neutral behavior |
| [Introduce Assertion](https://refactoring.guru/introduce-assertion) | Code relies on an unstated assumption | Assert it; no side effects, not for user input |

## Simplifying Method Calls

| Technique | Use when | Mechanics and cautions |
|---|---|---|
| [Rename Method](https://refactoring.guru/rename-method) | The name misleads | Add the new name, delegate, migrate callers |
| [Add Parameter](https://refactoring.guru/add-parameter) | The method needs more information | Check for a better home first |
| [Remove Parameter](https://refactoring.guru/remove-parameter) | Unused argument | Delete it; check overrides |
| [Separate Query from Modifier](https://refactoring.guru/separate-query-from-modifier) | A method returns a value and changes state | Split in two; mind atomicity |
| [Parameterize Method](https://refactoring.guru/parameterize-method) | Near-identical methods differ by a value | One method with a parameter |
| [Replace Parameter with Explicit Methods](https://refactoring.guru/replace-parameter-with-explicit-methods) | A flag selects the behavior | One method per behavior |
| [Preserve Whole Object](https://refactoring.guru/preserve-whole-object) | Several values pulled from one object | Pass the object, if the coupling is acceptable |
| [Replace Parameter with Method Call](https://refactoring.guru/replace-parameter-with-method-call) | The callee can get the value itself | Drop the argument |
| [Introduce Parameter Object](https://refactoring.guru/introduce-parameter-object) | Arguments recur together | Immutable object |
| [Remove Setting Method](https://refactoring.guru/remove-setting-method) | A field must not change after creation | Set it in the constructor |
| [Hide Method](https://refactoring.guru/hide-method) | Unused outside the class | Make private |
| [Replace Constructor with Factory Method](https://refactoring.guru/replace-constructor-with-factory-method) | Creation needs logic or a subtype | Static or factory method |
| [Replace Error Code with Exception](https://refactoring.guru/replace-error-code-with-exception) | Special return values signal failure | Throw; update every caller |
| [Replace Exception with Test](https://refactoring.guru/replace-exception-with-test) | An exception covers a checkable case | Check first, unless that introduces a race |

## Dealing with Generalization

| Technique | Use when | Mechanics and cautions |
|---|---|---|
| [Pull Up Field](https://refactoring.guru/pull-up-field) | Subclasses repeat a field | Move to parent |
| [Pull Up Method](https://refactoring.guru/pull-up-method) | Subclasses repeat a method | Make identical, then move up |
| [Pull Up Constructor Body](https://refactoring.guru/pull-up-constructor-body) | Constructors share code | Call a parent constructor |
| [Push Down Method](https://refactoring.guru/push-down-method) | Only some subclasses use it | Move down |
| [Push Down Field](https://refactoring.guru/push-down-field) | Only some subclasses use it | Move down |
| [Extract Subclass](https://refactoring.guru/extract-subclass) | Features used only in some cases | New subclass |
| [Extract Superclass](https://refactoring.guru/extract-superclass) | Two classes share behavior | New parent |
| [Extract Interface](https://refactoring.guru/extract-interface) | Clients use the same subset | Declare an interface |
| [Collapse Hierarchy](https://refactoring.guru/collapse-hierarchy) | Parent and child barely differ | Merge |
| [Form Template Method](https://refactoring.guru/form-template-method) | Same steps, different details | Skeleton in parent, steps overridden |
| [Replace Inheritance with Delegation](https://refactoring.guru/replace-inheritance-with-delegation) | Subclass uses only part of parent | Hold it as a field |
| [Replace Delegation with Inheritance](https://refactoring.guru/replace-delegation-with-inheritance) | Forwarding the whole interface of a true subtype | Inherit |
