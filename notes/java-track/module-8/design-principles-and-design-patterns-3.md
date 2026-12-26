# Design Principles And Design Patterns - 3

- Track: Backend - Java Track  |  Module: Module 8
- Speaker: Aashray
- Status: PAST

## Session notes (AI summary from Airtribe)

# Session Overview

These notes cover the **Observer** and **Strategy** design patterns, including how to distinguish Strategy from Factory.  
They also apply those patterns to a ride-booking example and discuss when to use patterns, how to approach refactoring, and what to look for in code reviews.

## Design patterns: purpose and judgment

Design patterns are reusable ways to describe solutions to recurring design problems. They are tools, not templates you must apply: a pattern is useful when it fits the problem and helps keep responsibilities clear.

Three broad categories were discussed:

- **Creational** — concerned with creating objects.
- **Structural** — concerned with how parts of a system are organized.
- **Behavioral** — concerned with how objects behave and interact. Observer and Strategy are both behavioral patterns.

**Key insight:** Understanding the design principles behind a pattern matters more than memorizing its name. If no pattern fits naturally, solve the problem using those principles instead of forcing a pattern onto it.

There may be roughly 20–25 patterns to learn, while a course might focus on around 10–12 commonly useful ones. A reasonable way to prioritize is to focus on patterns that appear often in production systems, company codebases, and interviews.

**Key takeaway:** Use patterns to clarify a design, not as a goal in themselves.

## Observer pattern

The **Observer pattern** models a one-to-many relationship between a **subject** and the observers interested in it. When the subject changes, it notifies its registered observers. Each observer decides what to do in response.

> The subject reports that something changed; it does not decide what every observer should do about it.

### Structure

A typical Observer design has these parts:

- A **subject** that maintains a list of observers.
- An **observer interface** with a callback, such as `onPriceChange` or `onStatusChanged`.
- **Concrete observers** that implement the callback with their own behavior.
- Operations to add and remove observers.
- A notification operation that calls each registered observer when the subject changes.

```text
Stock (subject)
  ├── maintains observers
  ├── addObserver(...)
  ├── removeObserver(...)
  └── notifyObservers(...)

StockObserver (interface)
  └── onPriceChange(...)

Concrete observers
  ├── buy observer
  ├── sell observer
  └── notification-only observer
```

The subject needs to know how to notify observers, but not what each observer will do. The subject has a list of observers; it does not own their lifecycles. The subject and observers can exist independently.

### Examples

- **Back-in-stock notifications:** A product’s inventory is the subject. Customers who select “Notify Me” are observers. When the product becomes available, the subject notifies them.
- **Stock-price events:** A stock is the subject. A buy observer, sell observer, dashboard, price-alert service, or logger can respond differently to a price change.
- **Ride-status alerts:** A ride notifies interested components when its status changes, such as an SMS service, driver app, or trip logger.

For example, when a stock reaches 95, the subject can notify all its observers. One observer might buy, another might sell, and another might simply notify a user. The event can be the same even though the responses differ.

**Key insight:** Each subject should maintain the observers interested in *that particular subject*; it should not notify unrelated observers.

### Observer and Pub/Sub

Observer and **Pub/Sub** share the idea of notifying multiple interested parties. In a single-system, low-level design context, this relationship is commonly described as the Observer pattern. A similar idea in distributed systems is commonly implemented as Pub/Sub architecture.

**Key takeaway:** Use Observer when a subject’s changes should reach multiple interested components without coupling the subject to each component’s behavior.

## Strategy pattern

The **Strategy pattern** encapsulates interchangeable ways to achieve the same goal. Each strategy follows a common contract, so the calling code can use a selected implementation without depending on its internal details.

> If the goal stays the same but there are several ways to reach it, make the method replaceable.

### How it works

1. Define a common contract for the operation.
2. Implement each alternative behind that contract.
3. Select the appropriate implementation for the situation or user choice.
4. Keep the surrounding workflow independent of the implementation’s details.

The strategy can be supplied or changed at runtime. The caller invokes the shared operation; the selected implementation determines what happens.

### Examples

- **Sorting:** Bubble sort, quicksort, and merge sort can all sort an array. The calling code can use one through a common contract without needing to know its internal algorithm.
- **Payments:** Credit card, debit card, net banking, UPI, PayPal, or crypto payment can each implement a payment strategy. A cart can call `pay` with the amount without containing the details of every payment method.
- **Database choice:** Code can be structured so that switching from MySQL to PostgreSQL involves selecting or adding the appropriate module instead of changing unrelated parts of the application.
- **Action-specific emails:** Separate strategies can handle different actions, such as sign-up or KYC-related emails. A map can associate an action with its implementation:
  - **Key:** action
  - **Value:** strategy implementation

  When an action occurs, the system looks up and invokes the corresponding strategy. Each implementation can own its email-building logic, so adding an action does not require extending a central chain of conditions.

### Why it helps

Keeping alternatives separate makes them easier to swap and maintain. For example, a cart can accept a payment strategy, calculate the amount, and invoke the strategy at checkout. Switching from credit card to UPI changes the supplied strategy, not the cart’s overall workflow.

A payment interface with separate implementations also connects to several design principles:

- **Single Responsibility Principle:** Each strategy owns the logic for its method.
- **Open–Closed Principle:** You can add an implementation without repeatedly changing the existing workflow.
- **Dependency Inversion Principle:** The calling code depends on the strategy abstraction rather than a specific implementation.

**Watch out:** A Strategy is not simply a way to create an object. It represents business logic or an algorithm the application can execute.

### Strategy versus Factory

A **Factory** focuses on creating and returning an object. A **Strategy** provides interchangeable behavior that the application can execute—for example, calculating a fare or completing a payment.

**Key takeaway:** Use Strategy when the operation stays conceptually the same but its implementation needs to vary.

## Quick Ride: applying Singleton, Strategy, and Observer

The ride-booking exercise combines three patterns, each with a distinct responsibility.

### Shared app settings: Singleton

The app needs one shared settings object with fixed values:

- App name: `Quick Ride`
- Currency: rupees
- Base fare: `50`

The requirement is that there be exactly one settings object, and that code cannot accidentally create another. This is the motivation for using a **Singleton**. The fixed pricing values can be initialized in the settings or supplied through its constructor.

### Fare calculation: Strategy

A ride’s fare depends on its selected ride type. Each type can implement a common fare-calculation contract, allowing a new type—such as Bike—to be added without continually extending conditional logic in the fare-calculation code.

Using the stated rates, the example fares for a 10 km ride are:

- **Economy:** ₹50 + (10 × ₹10) = **₹150**
- **Premium:** ₹50 + (10 × ₹18) = **₹230**
- **Shared:** 0.6 × (₹50 + (10 × ₹18)) = **₹138**

The rider can change the ride type before the ride starts. The fare strategy calculates the fare for the currently selected type.

> Settings provide shared configuration; a strategy calculates the fare; observers react to changes in ride status.

### Ride-status alerts: Observer

The ride is the subject. When its status changes, it notifies interested components without knowing their concrete classes. The statuses used in the example are:

`booked → started → completed`

Observers might include:

- **Rider SMS** — sends the rider a notification.
- **Driver app** — updates the status shown in the app.
- **Trip logger** — records the new status.

The ride can add or remove observers. Removing an observer unsubscribes it, so it will not be called on later status changes.

In the described implementation, notifications happen sequentially in the order observers were added. Parallel notification using a thread pool was mentioned as possible, but outside the scope of that implementation.

### Strategy and Observer design details

**Key insight:** Keep the responsibilities separate: settings hold shared configuration, a fare strategy calculates the fare, and ride observers respond to status changes.

**Key takeaway:** The three patterns solve different problems in the same design: Singleton provides one shared settings object, Strategy varies fare calculation, and Observer broadcasts status changes.

## Applying patterns and refactoring responsibly

### Avoid speculative complexity

How much modularity makes sense depends on what you know about the product and its likely direction. Discussions with teammates and product managers can help establish whether a feature is expected to remain narrow or expand.

If the product is confidently limited to one payment method for the foreseeable future, separate strategies for many hypothetical payment methods may add unnecessary complexity. If new methods are likely, supporting variation may be worthwhile.

**Watch out:** Don’t add flexibility just because a pattern exists. YAGNI—“You Aren’t Gonna Need It”—is a reminder not to design for speculative requirements without a current need.

### Refactoring legacy code

“If it works, don’t touch it” can be a reasonable stance when code is complex, poorly understood, or lacks strong test coverage. Refactoring may make future changes easier, but it can also break existing behavior or expose missed edge cases.

A practical approach is to discuss the change with the team:

1. Explain the issues you see in the current approach.
2. Ask whether the team wants to refactor or keep the existing structure.
3. Follow the agreed direction.
4. If refactoring is approved, test carefully for regressions and side effects.

Sometimes the team may choose to add another conditional rather than refactor. The right decision depends on factors such as timeline, testing risk, and other constraints.

**Key insight:** You do not need to identify the best design immediately. Implementing a solution, noticing its problems, and improving it is one way to develop design judgment.

**Key takeaway:** Match the design to present needs and likely product direction, and weigh the benefits of refactoring against its risks.

## Code review, AI-generated code, and PR scope

A code review should assess more than whether the business logic works. Structure, maintainability, and extensibility matter too. Code can be functional and still be difficult to change or poorly organized.

AI tools may generate code that uses recognizable patterns, but their output still requires knowledgeable review. Check whether it makes sense for the problem, follows appropriate design principles, and is suitable for the system’s scale.

> Getting things done is not enough; the goal is to get them done in the right way.

Software fundamentals matter both when reviewing AI-generated code and in interviews: engineers need to recognize mistakes, evaluate structure, and understand what the code does—not only produce code quickly.

### Reviewing changes across teams

A PR that changes a server, UI, and many unrelated components can be difficult to review. Smaller, domain-focused PRs—or stacked PRs—make it easier to review changes in the context of the component they affect.

When a large cross-team PR does arrive:

- Review the code owned by your team rather than attempting to assess unfamiliar codebases.
- Check that changes in your domain fit that component and are structurally sound.
- State the scope of your approval clearly, such as: “Approved for the payment module; I have not reviewed the checkout experience.”

**Watch out:** Don’t imply that your approval covers code you did not review.

**Key takeaway:** A strong review checks both behavior and design, and makes clear which parts of a change you have actually assessed.

## Quick reference

- **Observer:** One subject notifies many registered observers when it changes; observers decide how to respond.
- **Strategy:** A common contract lets the caller use interchangeable algorithms or business behaviors.
- **Factory vs. Strategy:** Factory creates objects; Strategy provides behavior to execute.
- **Singleton:** Use when the requirement is exactly one shared instance.
- **Ride example:** Settings = Singleton; fare calculation = Strategy; status alerts = Observer.
- **Design judgment:** Use patterns when they fit; don’t build speculative flexibility.
- **Refactoring:** Discuss the trade-off, then test carefully for regressions.
- **Code review:** Check structure as well as functionality; review what you understand and own.

