# Design Patterns Basics: Factory and Builder Pattern Explained

- Track: Backend - Java Track  |  Module: Module 8
- Type: Video
- Duration: 30 min

## Video notes (AI summary from Airtribe)

The video introduces **creational design patterns**, focusing on the factory and builder patterns. Design patterns are reusable approaches to recurring design problems—not libraries, frameworks, or fixed code templates. They help separate object creation from business logic, but should be used only when the added structure solves a real problem.

- **Factory pattern — “Which object should be created?”** A factory centralizes the choice of concrete implementation and returns it through a shared interface, so client code does not need to know the specific class or selection rules. The notification example shows a factory choosing an email or SMS notification based on the requested type. Factories are useful when selection depends on runtime input, configuration, environment, or business rules. Avoid adding one when it merely wraps a simple, stable constructor; unsupported options should fail clearly rather than return `null`.

- **Builder pattern — “How should this complex object be configured and assembled?”** A builder provides readable, named steps for setting required and optional values, applying defaults and validation, and producing the finished object with a `build()` call. It can make objects with many parameters easier to construct than long or overloaded constructors, and is especially useful when a valid, often immutable, result needs to be assembled carefully. For simple objects with only a few obvious parameters, a normal constructor is usually clearer.

The key distinction is that a **factory selects among product types**, while a **builder configures one product**. They can also be combined—for example, a factory can select a report format, while a builder sets that report’s title, date range, and other options. Keep each pattern’s responsibility clear and use it only when its benefits outweigh the extra abstraction.
