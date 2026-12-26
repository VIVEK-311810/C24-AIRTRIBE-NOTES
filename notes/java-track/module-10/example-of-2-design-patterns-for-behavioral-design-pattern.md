# Example of 2 design patterns for Behavioral Design pattern

- Track: Backend - Java Track  |  Module: Module 10
- Type: Video
- Duration: 29 min

## Video notes (AI summary from Airtribe)

The video explains two behavioral design patterns: **Strategy** and **Observer**, focusing on the different problems each solves.

- **Strategy pattern** encapsulates interchangeable algorithms behind a shared interface. A context delegates a task to whichever strategy it receives, so the context’s workflow doesn’t need to change when the algorithm changes. Examples include choosing shipping-fee rules at checkout, calculating banking interest, or selecting a navigation route. Strategies can be selected by a caller, configuration, or dependency-injection setup and tested independently.
- **Observer pattern** lets a publisher notify multiple subscribers when an event or state change occurs. For example, when an order is paid or shipped, separate listeners might send an email, update inventory, and record analytics. The publisher manages subscriptions and notifies listeners without needing to know their concrete implementations.

The key distinction is **selection versus notification**: Strategy chooses *how one task is performed*; Observer determines *who reacts when something happens*. The video also cautions against applying patterns unnecessarily: use them when growing conditional logic or tightly coupled reactions make code difficult to extend, maintain, or test. Its Java example describes an in-process, synchronous observer—not a durable, asynchronous message broker. A ride-booking app could use Strategy for fare calculations and Observer for ride-status notifications.
