# Design Principles And Design Patterns - 4

- Track: Backend - Java Track  |  Module: Module 9
- Speaker: Aashray
- Status: PAST

## Session notes (AI summary from Airtribe)

# Session Overview

These notes cover how to choose and apply design patterns, with detailed examples of **Chain of Responsibility**, **Decorator**, and **State**.  
They also summarize **Builder**, **Singleton**, **Strategy**, **Abstract Factory**, and **Observer**, plus practical advice for learning low-level design.

## Choosing and implementing design patterns

A **design pattern** is a reusable approach to a recurring problem—not a template you must copy exactly. A solution can differ from a familiar pattern and still be sound if it fits the problem and follows good design principles. Patterns are useful starting points, especially when you recognize a problem under interview time constraints.

> Focus on the design principles and the problem being solved—not on reproducing a pattern’s structure for its own sake.

### Abstract class or interface?

In a support-handler design, an **abstract class** can be useful when handlers share implementation or state—for example, a reference to the next handler—and when you want subclasses to provide required behavior.

An **interface** may be a better fit when the shared need is only a contract and there is no common implementation to provide. The choice depends on the design; a pattern does not mandate one or the other.

### Design principles involve trade-offs

Principles such as **DRY** (“Don’t Repeat Yourself”), the **Open–Closed Principle**, and **KISS** (“Keep It Simple”) can point in different directions. Applying a principle mechanically can make a design more complicated overall.

For example, if a domain is expected to have only two stable cases, a straightforward `if`/`else` may be simpler than building an extensible structure for hypothetical future cases. But simplicity is not a reason to ignore errors that would create a poor user experience.

**Key takeaway:** Treat patterns and principles as tools for solving the problem at hand, not rules to apply mechanically.

## Chain of Responsibility

The **Chain of Responsibility** pattern passes a request through an ordered sequence of handlers. Each handler checks whether it can deal with the request. If it can, it processes the request; otherwise, it forwards it to the next handler.

> Think of the chain as a linked list: each handler holds a reference to the next handler.

This is useful when several handlers may be able to deal with a request, and the sender should not need to know which one will ultimately handle it. It also avoids putting every condition into one large set of `if`/`else if` statements.

### Support-ticket example

A support flow might be:

```text
FAQ handler → Bot handler → Support executive → Senior executive
```

Each handler has a defined scope. For example, an agent might handle only particular ticket categories or be allowed to issue refunds only up to a certain amount.

A handler structure can include:

- A reference to the **next handler**.
- A way to check whether it can handle the request, such as `canHandle`.
- Its own processing behavior for requests it accepts.

The shared handler logic can handle delegation, while concrete handlers provide their eligibility rules and business behavior.

### How a ticket moves through the chain

1. Submit the ticket to the first handler.
2. The handler checks whether it can handle the ticket.
3. If it can, it processes the ticket and the chain stops.
4. If it cannot and a next handler exists, it forwards the ticket.
5. If the chain ends without a handler accepting the ticket, report that no handler could resolve it.

In one severity-based walkthrough:

- A **severity 1** ticket is handled by the FAQ bot.
- A **severity 2** ticket passes the FAQ bot and is handled by the junior agent.
- A **severity 3** ticket passes both and is handled by the senior engineer.
- A **severity 5** ticket passes through all three and reaches the end without a handler.

If `canHandle` returns `false`, the `if` body does not execute; control proceeds to the alternative branch, where the ticket can be passed to the next handler.

**Key insight:** Each handler owns its eligibility check and processing rules; the shared structure defines the common flow of handling or forwarding.

**Key takeaway:** Use Chain of Responsibility when a request should move through multiple handlers and the first suitable handler should take it.

## Decorator

The **Decorator pattern** adds optional features to an object by wrapping it in another object. A decorator has the same interface as the object it wraps, so decorators can be nested.

> Each decorator adds its own contribution to the wrapped object’s description and cost.

This avoids creating a separate class for every possible combination of features.

### Beverage example

A beverage can expose a description and a cost. Concrete beverages might include coffee and tea; optional additions might include milk, sugar, or jaggery. Customers can choose a beverage and add one or more toppings, potentially with quantities and costs—for example, two teaspoons of sugar.

In the worked price example:

- Simple coffee costs **$2.00**.
- Milk adds **$0.50**.
- Sugar adds **$0.25**.

Wrapping simple coffee in milk gives simple coffee with milk for **$2.50**. Wrapping that result in sugar gives simple coffee with milk and sugar for **$2.75**.

Each decorator adds to the description and cost it receives. It does not need to know whether it is wrapping a plain beverage or another decorator.

### Building a decorator chain

The wrappers can be nested directly:

```java
new SugarDecorator(
    new MilkDecorator(
        new SimpleCoffee()
    )
)
```

Or you can store each intermediate object:

```java
Coffee coffee = new SimpleCoffee();
Coffee withMilk = new MilkDecorator(coffee);
Coffee withMilkAndSugar = new SugarDecorator(withMilk);
```

Both forms build the same chain. The constructor accepts the shared beverage type, so it can receive a plain beverage or another decorator that implements that type. The caller chooses which decorators to apply; there is no need for a special “coffee with milk and sugar” class.

### Composition as an alternative

A design that makes a coffee object contain milk, sugar, or jaggery can also solve the problem. It is a valid alternative, but it is not necessarily the Decorator pattern.

**Key takeaway:** Use Decorator when optional add-ons should be composed as wrappers, avoiding a class for every combination.

## State

The **State pattern** represents behavior that depends on an object’s current state. The object exposes actions, while its current state determines how those actions behave or whether they are allowed.

> The entity exposes capabilities; the current state determines how those capabilities behave.

Instead of scattering state-dependent rules across a large set of conditionals, the entity can delegate actions to an implementation for its current state.

### Document workflow

A document might move through these states:

1. **Draft:** The document can be edited. Submitting it moves it to review.
2. **In review:** The document is already submitted, so submitting it again has no effect. It may be approved or returned for revisions.
3. **Approved:** Approval can move the document to published.
4. **Published:** The document cannot be edited or submitted for review again.

If revisions are needed, the document can return to Draft, be edited, and then be submitted again.

When an action triggers a transition, the document’s state is updated. For example, `document.submit()` can delegate to the current state’s submit behavior; in the Draft state, that behavior submits the document and changes its state to Review.

The document’s user-facing actions—such as `edit`, `submit`, and `approve`—are distinct from an implementation mechanism such as `setState`, which updates its current state.

### State-specific permissions and behavior

If an action’s implementation is the same in every state, it can remain a shared method while the state determines whether the action is permitted. If the action’s logic itself differs between states, that behavior can be implemented separately for each state.

An API-driven screen offers a simple analogy: in **Loading**, show a loader; in **Error**, show an error message; in **Success**, show the content.

### Invalid actions and contracts

Rejecting an action in a particular state is not automatically a **Liskov Substitution Principle (LSP)** violation. It becomes a substitutability concern if a shared contract promises that an operation will succeed, but some implementations cannot meet that promise. The contract should make clear how invalid actions are represented.

A system might throw an exception when an action is invalid. But throwing an exception only changes how the failure is reported; it does not, by itself, resolve a contract problem. The caller must handle the failure appropriately—for example, by showing a clear message rather than allowing the application to crash or confuse the user.

Separate validation methods such as `canEdit`, `canApprove`, or `canSubmit` can help a client avoid offering unavailable actions. However, they add complexity, and the action itself still needs to enforce its rules. Otherwise, the validation and action logic can drift apart.

**Key insight:** The pattern fits when an entity’s behavior changes across its lifecycle—not merely when it has a state value.

**Key takeaway:** Use State when an object’s current state meaningfully changes how its actions behave or whether they are allowed.

## Strategy

The **Strategy pattern** is useful when there are multiple ways to accomplish the same task and you want to choose an implementation at runtime.

Examples include choosing:

- A payment method, such as UPI or credit card.
- A sorting algorithm.

Each strategy implements a common abstraction. For example, different sorting strategies can accept an array and return it sorted. The calling code selects the strategy without depending directly on a particular algorithm.

Strategy can support the **Dependency Inversion Principle** when higher-level code depends on a strategy abstraction, such as an interface, rather than on a concrete implementation.

**Key takeaway:** Use Strategy when you need interchangeable ways to accomplish the same goal and want to select among them at runtime.

## Abstract Factory

The **Abstract Factory** pattern creates families of related objects so that the objects stay consistent with one another.

For example, a Mac setup may need a Mac button, keyboard, and mouse; a Windows setup needs corresponding Windows components. Selecting each component independently risks mixing incompatible products. A factory lets the client request a particular product family instead.

**Key takeaway:** Use Abstract Factory when related objects should be created as a consistent family.

## Observer

The **Observer** pattern lets multiple subscribers receive updates when a subject changes.

For example, users can subscribe to an out-of-stock product. When it becomes available, the subject notifies its subscribers. The subject controls when notifications are sent; each subscriber decides what to do in response.

> The subject controls when updates are sent, but subscribers control what they do with them.

**Key takeaway:** Use Observer when multiple subscribers need to be notified about changes to a subject.

## Builder and Singleton

### Builder

The **Builder pattern** helps construct complex objects with many fields, especially when some fields are required and others are optional. It provides a step-by-step way to specify values before creating the object, avoiding a large set of constructors for different combinations. It is also useful when the resulting object has immutable fields.

**Key takeaway:** Use Builder when an object has many construction options and you want to assemble it step by step.

### Singleton

The **Singleton pattern** provides one shared instance of a class for a relevant application or module lifecycle, rather than allowing multiple instances to be created. It may be useful when multiple instances would duplicate shared state or resources, such as configuration settings or database connections.

**Key takeaway:** Use Singleton when a shared resource or state should be represented by one shared instance.

## Practising low-level design

Understanding a solution while reading it is not the same as being able to produce it from scratch. Design patterns, like DSA and high-level design, require active practice.

For Chain of Responsibility, focus on the reasoning behind the structure:

- The requirement is to build a **chain**.
- A chain needs links, so each handler needs a reference to the next handler.
- Each handler needs a way to decide whether it can take responsibility for a request.
- Each handler needs a way to process a request it accepts.

A practical approach is to study a pattern, recreate the example without looking at the code, and repeat until you can write it independently. Then practise broader LLD questions that combine multiple patterns. The suggested practice was to solve each pattern at least once or twice, then work through around ten LLD questions involving a mix of patterns.

**Key takeaway:** Rebuild designs yourself; understanding the reasoning is more useful than memorizing a solution.

## Quick reference

- **Chain of Responsibility:** Pass a request along handlers until one handles it or the chain ends.
- **Decorator:** Wrap an object in same-interface decorators to add optional features.
- **State:** Delegate behavior to the object’s current state when behavior changes across a lifecycle.
- **Strategy:** Select among interchangeable implementations of the same task at runtime.
- **Abstract Factory:** Create a consistent family of related objects.
- **Observer:** Notify multiple subscribers when a subject changes.
- **Builder:** Assemble complex objects step by step.
- **Singleton:** Provide one shared instance for a relevant lifecycle.
- **Practice rule:** Re-create examples from memory, then apply the ideas to mixed LLD problems.

