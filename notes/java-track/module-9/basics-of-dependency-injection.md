# Basics of Dependency Injection

- Track: Backend - Java Track  |  Module: Module 9
- Type: Video
- Duration: 28 min

## Video notes (AI summary from Airtribe)

The video explains **dependency injection (DI)** as a way for a class to receive the objects it needs from outside, rather than creating them internally. The laptop-and-charger analogy illustrates the benefit: keeping components separate makes them easier to replace when something changes.

Using an order service as an example, the video identifies collaborators such as a repository, payment gateway, clock, and notifier. If the service constructs concrete implementations itself, it becomes tightly coupled to infrastructure, harder to configure, and difficult to test. With DI, the service declares its needs—usually through its constructor—and an external part of the application supplies the implementations.

Key points include:

- **Constructor injection** is the preferred default for required dependencies: it makes requirements visible, supports immutable fields, and helps ensure objects are created in a valid state.
- **Setter injection** can suit optional or reconfigurable dependencies, while **method injection** can supply a collaborator only to the operation that needs it. Field injection is less explicit and can make classes harder to construct and test outside a framework.
- A **composition root**—often the application’s startup code—creates concrete dependencies and wires them together. For larger applications, a DI container can automate construction, dependency resolution, scopes, and lifecycle management.
- Dependencies do not always need to be interfaces. Use abstractions when there are multiple implementations, test substitutes, or changeable external boundaries; use concrete classes when they are stable and an abstraction adds little value.
- DI makes testing easier: unit tests can provide fakes, in-memory repositories, and fixed clocks instead of making real database or network calls. Integration tests can use real adapters in a controlled setup.
- Choose dependency lifetimes carefully—such as singleton, transient, or request scope—and avoid letting long-lived objects retain short-lived dependencies. Circular dependencies often indicate tangled responsibilities.
- DI and the **dependency inversion principle** are related but distinct: DI is a construction technique, while dependency inversion is an architectural design rule.

The central takeaway is to make dependencies visible, provide them from outside the business class, and manage their creation and lifecycle at the appropriate boundary.
