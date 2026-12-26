# Understanding SOLID Principles

- Track: Backend - Java Track  |  Module: Module 9
- Type: Video
- Duration: 31 min

## Video notes (AI summary from Airtribe)

The video introduces the **SOLID principles** as guidelines for making object-oriented code easier to extend, test, reuse, and maintain. Their goal is to keep changes localized—not to create as many classes or interfaces as possible.

- **Single Responsibility Principle (SRP):** A class should have one cohesive responsibility, or one main reason to change. For example, a report workflow can coordinate the process while separate components handle data access, formatting, and delivery.
- **Open–Closed Principle (OCP):** Code should support extension without requiring unnecessary changes to stable existing code. A discount policy interface, for instance, can allow new discount types to be added as separate implementations.
- **Liskov Substitution Principle (LSP):** An implementation or subclass must honor its base type’s behavioral promises. If a payment type cannot refund, it should not implement a contract that requires refunds.
- **Interface Segregation Principle (ISP):** Clients should not be forced to depend on operations they do not use. Separate printer, scanner, and fax capabilities rather than requiring every device to implement one broad interface.
- **Dependency Inversion Principle (DIP):** High-level business logic should depend on stable abstractions rather than changeable technical details. For example, an order service can use a notification contract while email providers or other adapters implement it.

The video also identifies warning signs such as classes that change for unrelated reasons, growing conditional switches, unsupported operations in subclasses, oversized interfaces, and business services that construct or directly depend on vendor SDKs. It recommends applying SOLID incrementally where real change or testing problems exist, avoiding unnecessary abstractions for small, stable programs. The overall aim is to reduce the “blast radius” of change and make behavior easier to test and substitute.
