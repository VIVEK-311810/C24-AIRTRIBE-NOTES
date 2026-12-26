# Example of 2 design patterns for Creational Design pattern

- Track: Backend - Java Track  |  Module: Module 10
- Type: Video
- Duration: 26 min

## Video notes (AI summary from Airtribe)

The video explains two creational design patterns—**Factory Method** and **Builder**—and how to choose between them.

- **Factory Method** handles the question **“Which product should be created?”** It hides concrete product selection behind abstractions. For example, a logistics workflow can use a truck for road deliveries or a ship for sea deliveries, while keeping the shared delivery-planning logic in one place. The video distinguishes the formal Factory Method pattern, which uses a creator hierarchy and an overridable factory method, from a simpler static factory helper.
- **Builder** handles **“How should this complex product be assembled?”** It constructs one object through readable, named steps. Using an HTTP request as an example, required values such as method and URL can be provided first, while optional values such as headers, timeouts, retries, and body can be set as needed. The builder can supply defaults, validate inputs, and produce an immutable finished object.

Use neither pattern when object creation is straightforward; a simple constructor is often enough. Factory Method can add extra classes and inheritance, while Builder adds code, so both should be used when they reduce real complexity. They can also work together: a factory selects a platform-specific builder, and that builder configures and validates the final object.

**Key takeaway:** Factory Method chooses the product; Builder assembles it.
