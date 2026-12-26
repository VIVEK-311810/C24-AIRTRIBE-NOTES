# Low Level Design 

- Track: Backend - Java Track  |  Module: Module 9
- Speaker: Aashray
- Status: PAST

## Session notes (AI summary from Airtribe)

# Session Overview

The design discussion covered how to plan a system before coding, when code-level contracts or diagrams are useful, and how design information serves different audiences.  
The e-commerce example combines **Observer**, **Chain of Responsibility**, **Strategy**, and **Decorator** to handle order events, fraud checks, delivery channels, and message formatting.

## Design before implementation

Before writing business logic, decide on the system’s structure: which classes exist, what each is responsible for, what contracts they expose, and how they relate.

> Start with a design in mind; don’t jump straight from reading the problem to coding.

UML can make that structure explicit, including class relationships, cardinality, and which classes implement which interfaces. But a separate diagram is not the only way to express a design. Code that defines classes, variables, methods, and relationships—with placeholder behavior or hard-coded returns—can also act as a **code-level design**. It captures structure and contracts before the business logic is filled in.

**Key insight:** Separate a system’s **structure and contracts** from its **business logic**. You can define the former before implementing the latter.

### Choosing a design artifact in an interview

In a time-limited interview, detailed UML can take time away from implementation. A practical approach is to make the design concrete quickly—often by writing class and method contracts in code—then use the remaining time to implement the behavior.

This is not a reason to skip design. It is a way to ensure the design leads to something demonstrable within the available time.

**Watch out:** Spending too long on a separate diagram can leave too little time to show a working implementation.

**Key takeaway:** Make the design explicit, but choose a format and level of detail that fit the task and the time available.

## Design documentation, audiences, and onboarding

Design materials answer different questions for different readers:

- **High-level design (HLD)** describes what the system does and how it is structured.
- **Low-level design (LLD)** can clarify component boundaries, public APIs, class relationships, and how parts of a system connect.
- **Code** shows the current implementation and business logic.
- **Design documents and recordings of design discussions** can preserve interface contracts and the reasoning behind design choices.

External or partner teams generally need to know what requests to send, what responses to expect, and what data is stored. Security or architecture reviews may need information about data, system flows, and qualities such as reliability, consistency, maintainability, or scalability. Internal implementation choices—such as using Observer, Decorator, or Builder—are usually most relevant to the developers working on that codebase.

LLD can also be useful for onboarding: a diagram or document may help a new team member understand how many classes relate without reading every line of code. That is a valid use alongside code-level contracts; different readers may prefer different ways of navigating a system.

> LLD can make the boundaries between components clearer, so teams can work on separate services without needing to know every implementation detail.

**Key takeaway:** Use design materials to make boundaries, contracts, and reasoning accessible; choose the format based on who needs the information and why.

## Observer: notify services of order events

The **Observer pattern** lets an order act as a subject that notifies interested services when an order-specific event occurs. This separates placing an order from the work that each subscribing service performs in response.

Example observers include:

- Inventory service
- Analytics service
- Notification service

When a new order is placed, the subject notifies its observers. The order-processing code does not need to contain every service’s response logic.

**Key insight:** Observers are about distributing an event to interested services, not about deciding whether a later customer-facing notification is allowed.

**Key takeaway:** Use Observer when multiple services need to respond to an order event without coupling order placement to each service’s work.

## Chain of Responsibility: run fraud checks in sequence

The **Chain of Responsibility pattern** passes an order through a sequence of checks. Each check either allows processing to continue or rejects the order. A rejection stops the chain and blocks the customer notification.

The checks in this example are:

1. **Amount checker:** Reject orders exceeding **$10,000**.
2. **Location checker:** Reject orders from blacklisted countries or locations the business does not serve.
3. **Frequency checker:** Reject when the same user places **more than 5 orders per hour**.

> A failed fraud check blocks the notification; there is no need to continue through the remaining checks.

**Watch out:** In the described flow, order-event observers may already have received the order event before the fraud checks run. Blocking the customer notification does not undo those earlier event notifications.

**Key takeaway:** Use a chain when checks run in sequence and any check can stop the remaining processing.

## Strategy: select the notification channel at runtime

The **Strategy pattern** represents delivery channels as interchangeable choices. The system can select or switch the channel at runtime—for example, between:

- Email
- SMS
- Push notification

The order-processing and message-formatting logic can use a different delivery method without being tied to one fixed channel.

**Key takeaway:** Use Strategy when you need to change a delivery approach at runtime while keeping the rest of the flow independent of that choice.

## Decorator: add optional message formatting

The **Decorator pattern** adds formatting around a base message without creating a separate message class for every combination of options.

The message structure works as follows:

- A **message interface** defines the message-content operation.
- A **base message** implements that interface and uses the order entity to produce details such as the item and amount.
- A **message decorator** also implements the interface and wraps another message. The wrapped object can be the base message or another decorator.
- Each concrete decorator gets the wrapped message’s content and adds its own formatting.

Example decorators include:

- **Urgency decorator:** Adds an “urgent” tag or prefix for high-value orders.
- **Timestamp decorator:** Adds the order’s timestamp as a prefix. The demonstration used a hard-coded time; it could instead use the current time.
- **Signature decorator:** Adds the seller’s or company’s signature at the end of the message.

Because decorators can wrap one another, formatting is optional and stackable. A message might include urgency, a timestamp, and a signature—or only a timestamp and signature—without changing the base message.

**Watch out:** Decorator order can affect the resulting output. For example, applying the urgency and timestamp decorators in different sequences can change whether the timestamp or urgent marker appears first. Check the composition order against the desired presentation.

**Key takeaway:** Use Decorator to add optional, composable behavior around a base object; verify the wrapping order when presentation depends on it.

## Putting the patterns together

The system separates four responsibilities:

1. An order is placed, and **Observer** notifies order-related services such as inventory, analytics, and the notification service.
2. **Chain of Responsibility** runs the fraud checks in sequence.
3. If the checks allow processing, **Strategy** selects the delivery channel.
4. **Decorator** adds the requested formatting to the base order message, and the formatted message is sent.

For a normal order, observers receive the event, the order passes the checks, and the formatted message is delivered through the selected channel. If a fraud check rejects the order, the customer notification is blocked—even though order-related services may already have received the event. Switching from email to SMS does not require changing the event, fraud-check, or formatting responsibilities.

**Key takeaway:** Keep event distribution, fraud decisions, channel selection, and message formatting as distinct responsibilities so each can vary independently.

## Quick reference

- **Observer** — notify multiple services when an order event occurs.
- **Chain of Responsibility** — run fraud checks in order; stop when one rejects.
- **Strategy** — choose or switch the notification channel at runtime.
- **Decorator** — add optional formatting by wrapping the message; composition order can affect output.
- **Design first** — define responsibilities and contracts before business logic.
- **Choose documentation for its audience** — HLD for the system view; LLD and code-level contracts for component boundaries and interfaces; code for current implementation details.

