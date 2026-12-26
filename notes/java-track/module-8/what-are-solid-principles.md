# What are SOLID Principles

- Track: Backend - Java Track  |  Module: Module 8
- Type: Video
- Duration: 30 min

## Video notes (AI summary from Airtribe)

The video introduces the **SOLID principles** as guidelines for making software easier to change, extend, read, and test. Using a food-delivery app that grows from a few features to many restaurants, payment options, promotions, and notifications, the speaker explains that the challenge is adding new capabilities without breaking existing ones.

The principles aim to encourage **high cohesion**, **low coupling**, and **localized change**. They are not rigid laws, nor do they mean creating an interface for every class or splitting everything into tiny methods. They’re prompts for finding meaningful boundaries and avoiding unnecessary complexity.

- **S — Single Responsibility Principle:** A class or module should have one focused reason to change. For example, order calculation, persistence, and notifications should be handled by separate components rather than bundled into one `OrderService`.
- **O — Open-Closed Principle:** Code should support expected variations through extension instead of repeatedly changing stable central logic. For example, a checkout can use a common payment interface with separate card, UPI, or wallet implementations, rather than accumulating `if/else` branches.
- **L — Liskov Substitution Principle:** A subtype should be usable wherever its parent type is expected without breaking the parent’s behavioral promises. If some birds cannot fly, for instance, flight should not be required by a general `Bird` abstraction; it can be represented as a separate capability.
- **I — Interface Segregation Principle:** Clients should not be forced to depend on operations they do not need. Split overly broad interfaces into cohesive capability-based ones—for example, a robot worker may need a `Workable` interface but not eating or sleeping operations.
- **D — Dependency Inversion Principle:** High-level policies should depend on abstractions rather than specific technical implementations. An order service can depend on a `PaymentGateway` interface, allowing Stripe, Paytm, or a fake test gateway to be supplied. Dependency injection is a common way to provide the implementation, but it is not the principle itself.

Overall, SOLID helps keep changes focused and makes systems easier to evolve and test, while avoiding abstractions that do not solve a real problem.
