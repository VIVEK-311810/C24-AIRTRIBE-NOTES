# When to use abstract classes vs when to use interfaces

- Track: Backend - Java Track  |  Module: Module 8
- Type: Video
- Duration: 25 min

## Video notes (AI summary from Airtribe)

The video explains how to choose between **abstract classes, interfaces, and composition** in Java.

- **Use an abstract class** when types belong to a closely related family and need shared instance state, constructors, protected helpers, or a common algorithm. For example, PDF and CSV document processors might inherit a shared workflow that validates a source, processes it, and saves the result, while each supplies its own parsing logic.
- **Use an interface** to define a role or capability that unrelated classes can share. Examples include payment gateways, notifiers, retryable operations, and storage or encryption capabilities. Interfaces support flexible implementations, multiple capabilities per class, and easier testing through substitutes such as fakes.
- **Use composition** when a class needs to collaborate with or reuse a separate service—such as a logger, formatter, or storage component—rather than inherit its behavior.

Both abstract classes and interfaces define abstractions and support runtime polymorphism. Abstract classes can hold per-object state and have constructors, but a Java class can extend only one class. Interfaces have no constructors or per-object state, and a class can implement multiple interfaces. Modern interfaces can include default, static, and private methods, but these do not make interfaces a replacement for stateful base classes.

The practical guideline is to first ask whether an abstraction is needed. If unrelated types need to meet the same contract, or one type needs several independent capabilities, prefer an interface. If a coherent family shares meaningful state or a stable algorithm with customizable steps, consider an abstract class. If the goal is only code reuse, consider composition or a helper instead of creating inheritance.

The video also cautions against deep inheritance hierarchies, overly broad interfaces, casually exposed protected fields, and forcing abstract-class-style stateful logic into interfaces. When clients need a stable contract, they should generally depend on the interface rather than a concrete implementation.
