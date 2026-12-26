# Introduction to Common Design Patterns in Java

- Track: Backend - Java Track  |  Module: Module 9
- Type: Video
- Duration: 31 min

## Video notes (AI summary from Airtribe)

The video introduces **design patterns** as named, reusable approaches to recurring software problems. They are not code to copy blindly: developers should recognize when a pattern fits and understand its tradeoffs.

It groups the patterns into three categories:

- **Creational** — manage how objects are created: **Factory**, **Builder**, and **Singleton**.
- **Structural** — help objects or systems work together: **Adapter**, **Decorator**, and **Facade**.
- **Behavioral** — manage algorithms and communication: **Strategy** and **Observer**.

The video explains each pattern with examples and guidance:

- **Factory:** Selects and creates one of several product types, such as an email, SMS, or Teams notifier. Useful when creation depends on configuration, input, or business rules; unnecessary for a single, straightforward object.
- **Builder:** Assembles a complex object step by step, such as an HTTP request with optional headers, timeouts, retries, and a body. It improves readability and can validate the complete configuration before creating an object.
- **Singleton:** Provides controlled access to one shared instance, for cases such as a process-wide registry. The video cautions that a single instance should be a genuine requirement and mentions Java enum singletons and application-managed scopes.
- **Adapter:** Translates between incompatible interfaces or data formats, such as connecting an application’s payment interface to a legacy or third-party payment API.
- **Decorator:** Wraps an object that implements the same interface to add optional behavior, such as caching or logging around a database repository.
- **Facade:** Offers a simple, high-level interface over a complex subsystem—for example, a checkout operation that coordinates inventory, payment, shipping, and notifications.
- **Strategy:** Encapsulates interchangeable algorithms behind a shared interface, such as different shipping-cost or fare-calculation methods. This can avoid growing conditional logic and allow strategies to change at runtime.
- **Observer:** Lets one publisher notify multiple registered listeners without depending on their concrete types. For example, an order event might trigger inventory, analytics, email, and loyalty handlers. The video also notes that event delivery, ordering, and failure handling should be considered.

The main takeaway is that patterns can be combined to solve a feature, but should be used when they address a real recurring problem—not added for their own sake.
