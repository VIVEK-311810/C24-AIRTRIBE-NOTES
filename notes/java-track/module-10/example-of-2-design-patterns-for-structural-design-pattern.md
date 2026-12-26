# Example of 2 design patterns for Structural Design pattern

- Track: Backend - Java Track  |  Module: Module 10
- Type: Video
- Duration: 26 min

## Video notes (AI summary from Airtribe)

The video explains two structural design patterns in Java: **Adapter** and **Decorator**. Structural patterns organize classes and objects into larger structures, typically using composition and delegation rather than deep inheritance.

- **Adapter** makes incompatible interfaces work together. It sits at an integration boundary and translates one system’s contract into another’s—for example, wrapping a legacy payment SDK so an application can use its standard `PaymentGateway` interface. The adapter may convert amounts, map results, and translate exceptions. It should focus on compatibility, not business rules such as discount eligibility or fraud detection.
- **Decorator** adds optional behavior while preserving the same interface. A payment gateway can be wrapped with logging, metrics, retries, or idempotency behavior. Wrappers can be combined in different orders, avoiding the many subclasses that inheritance could require. The order matters: for instance, placing metrics inside a retry wrapper can measure each attempt.

The patterns can also be combined: an adapter can translate a vendor’s payment API, while decorators wrap it to add logging, metrics, or retries. The application can assemble the chain and inject the outermost component; tests can use fakes to verify translations, delegation, retry behavior, and wrapper order.

**Key distinction:** an adapter changes or translates an interface; a decorator keeps the interface and adds behavior. The speaker’s takeaway is: **“Adapt at the boundary and decorate around the behavior.”**
