# Design Principles - I

- Track: Backend - Java Track  |  Module: Module 6
- Speaker: Aashray
- Status: PAST

## Session notes (AI summary from Airtribe)

# Session Overview

Design principles are practical guides for writing code that is easier to maintain, test, and extend—not rules to apply mechanically.  
The notes cover **DRY**, **KISS**, and **YAGNI**, then the **Single Responsibility**, **Open–Closed**, and **Liskov Substitution** principles.  
Examples focus on repeated invoice calculations, readable conditional logic, employee responsibilities, and extensible payment processing.

## Why design principles matter

**Design principles** help you apply programming concepts in ways that can make code more reusable, robust, maintainable, and adaptable. Think of them like traffic rules: shared guidance helps people make consistent choices and reduces the chance of things going wrong.

But principles are guidance, not a reason to add complexity. For a small problem, a straightforward `if/else` may be clearer than introducing extra modules or abstractions.

> Use design principles to help solve the problem, not to make a small problem unnecessarily complicated.

You can’t predict every future requirement. A factory system designed around human workers might account for shifts and lunch breaks, only for the factory to introduce robots later. No initial design can anticipate every detail of how a system might evolve.

Aim to support foreseeable needs while keeping the design reasonably easy to adapt. Supporting roughly **two to three years of use cases** was offered as a practical sign of a decent design—not a guarantee that refactoring will never be needed. Planning for an unknowable ten-year future is not realistic.

A useful way to learn these principles is to review a small piece of problematic code, identify what feels difficult or risky, and then compare those observations with a better design. That helps you understand *why* a change is useful rather than memorizing a rule without context.

**Key takeaway:** Design for the needs you can reasonably foresee, and keep simplicity in balance with adaptability.

## DRY: Don’t Repeat Yourself

**DRY** means avoiding duplicated knowledge or logic. When the same rule or calculation appears in several places, a future change must be made everywhere. If one copy is missed, the application can behave inconsistently.

> If a rule changes, aim to have one obvious place to update it—not several copies to hunt down.

### Invoice and receipt example

If invoice and receipt code both calculate tax and the total amount, you can reduce duplication by:

- Extracting the repeated calculation into a shared method and calling it from both places.
- Storing the tax rate as a constant rather than repeating a literal such as `0.18`.

If the tax rate changes from 18% to 15%, a shared constant is less likely to be updated in one place but forgotten in another.

A shared method can be worthwhile even if the calculation is currently only one line. Consider whether the logic is a distinct responsibility and how it may evolve. For example, tax calculation could become more involved if different products have different rates. For a simple case, a separate tax method is optional; it becomes more useful when the tax logic is distinct or complex.

Copying code can seem faster, especially when another module contains logic that is almost what you need. But the original may later change—for example, because a dependency is updated for security reasons. A copied version elsewhere will not automatically receive that change.

**Key insight:** Don’t judge whether a method is worthwhile solely by its current line count. Consider whether it represents a separate responsibility and how it may change.

**Key takeaway:** Keep each rule or piece of knowledge in one clear place when duplication could cause inconsistent updates.

## KISS: Keep the code simple and readable

**KISS** stands for **“Keep it simple, stupid.”** The focus here is readability: make the code as straightforward to understand as possible.

Suppose code handles an item, its quantity, and whether it has been paid for. A deeply nested or repeated set of conditions can make readers mentally combine several checks to understand each outcome. You can make the flow clearer by handling exceptional cases first and returning immediately:

```text
if item is null:
    handle the missing item
    return

if item is empty:
    handle the empty item
    return

if quantity <= 0:
    handle the invalid quantity
    return

if payment is pending:
    handle the pending payment
    return

proceed with shipping
```

After each check passes, later code can rely on it. For example, after checking that the item is not `null`, there is no need to check again before using it.

A `null` item and an empty item are different: calling an `isEmpty` operation on `null` can fail. Even if the business rule treats both as “no item,” check for `null` before calling methods on the item.

This refactoring is about making the existing behavior easier to understand, not changing the functionality or adding new error handling. KISS also does not require moving every check into a separate validator method or module.

**Key takeaway:** Prefer a clear, direct flow—such as early returns—when it makes existing behavior easier to follow.

## YAGNI: You Aren’t Gonna Need It

**YAGNI** means implementing only the functionality you currently need. A feature being discussed as a possible future capability is not, by itself, a reason to build it now.

> If the requirement is to implement addition, implement addition—not subtraction, multiplication, and division just because a calculator might eventually need them.

Building unrequested features can waste development time and create code that still needs maintenance. Unused code may depend on libraries that later need security updates, and future developers may assume that code already present in the codebase has been tested and works. If it has never been exercised, building on top of it can lead to unexpected debugging work.

**Key takeaway:** Build for actual requirements, not for features that might be wanted someday.

## Single Responsibility Principle (SRP)

The **Single Responsibility Principle** says that a class should have **one reason to change**. Its methods and data should work together around a responsibility; unrelated work should be moved elsewhere.

> Keep related behavior together, and move behavior that does not belong to that responsibility out.

This does **not** mean one class per method. Several related database operations—such as saving, reading, updating, and deleting employees—can belong in one repository class. The question is whether the class’s behavior fits together around the same responsibility.

### Employee and payslip example

Suppose an existing class creates an employee, saves the employee to a database, calculates pay, and generates a payslip. A new requirement asks for the payslip to be emailed. Adding a `sendEmail` method to the same class might be the quickest change, but the class would now have several reasons to change: employee data, persistence, pay calculation, payslip generation, and email delivery.

A responsibility-focused design could separate the work:

- **Employee entity:** Holds employee data, such as name and salary.
- **Employee repository:** Handles storing and retrieving employee records.
- **Pay calculator:** Calculates pay and, where appropriate, related tax calculations.
- **Payslip generator:** Produces the payslip.
- **Email functionality:** Sends the generated payslip.

Then, if the database changes, the repository is the focused area to change. If pay-calculation logic changes, the pay calculator is the focused area to update and test.

The exact boundary is not always obvious. It may be reasonable to keep pay calculation and payslip generation together if they are closely related and simple. If pay calculation grows—for example, to handle different tax regimes—it may make sense to give it a dedicated structure. The principle guides the decision; it does not dictate that every small operation gets its own class.

Separating responsibilities can also reduce dependencies. A class that handles database work may need database connections, credentials, and queries. Keeping those details inside an employee class ties employee data to persistence concerns.

**Key takeaway:** Group behavior by responsibility so a change in one area is less likely to involve unrelated code.

## Open–Closed Principle (OCP)

The **Open–Closed Principle** says that software should be **open for extension but closed for modification**. Ideally, adding a new capability lets you add a new implementation without repeatedly changing a stable central flow.

### Payment-method example

A payment flow might select a processor with conditions:

```text
if type is UPI:
    process UPI payment
else if type is credit card:
    process credit-card payment
else if type is debit card:
    process debit-card payment
```

Adding another method, such as net banking, is possible by adding another branch. The concern is that every new method requires modifying the central payment flow. Payment processing is a critical user journey, and a change to central logic can affect existing methods.

Real payment providers can also have substantial differences in validation, fraud checks, bank rules, and processing. Putting all of that logic into one conditional makes the flow harder to maintain and can blur responsibilities.

A more extensible design defines a shared **interface**—a contract for the operations payment methods need to support, such as validation and payment. Each payment method implements its own behavior:

- UPI provides UPI-specific validation and payment logic.
- Credit card provides credit-card-specific validation and payment logic.
- A new option, such as crypto or a wallet, provides its own implementation.

The central processing flow receives a payment method and amount, then calls the operations in the required order without checking which concrete payment type it received. It can coordinate common steps:

1. Validate the payment details.
2. If validation fails, report an appropriate error.
3. If validation succeeds, trigger payment.
4. Handle success or failure—for example, by asking the user to retry after a failure.

A payment made through a UPI app might ultimately use a credit card, such as a RuPay credit card linked to the app. The interaction may be identified as UPI even though the underlying payment needs credit-card processing. This illustrates why relying on a simple type check can be risky when the type and payment details do not align.

An **interface** is a good fit when you want to share a contract, not shared state or method implementation. An **abstract class** is more suitable when there is shared state or behavior to reuse.

**Key insight:** The goal is not merely to make another `else if` possible. It is to make adding a payment method less likely to disturb existing payment behavior.

OCP is different from DRY:

- **DRY** is about avoiding duplicated knowledge or logic.
- **OCP** is about extending behavior without modifying stable existing code.

Separating payment methods reduces coupling, but it does not guarantee that failures cannot affect the wider application. An unhandled exception can still propagate to the caller, so the shared flow must handle failures appropriately.

**Key takeaway:** Add new behavior through new implementations when possible, rather than repeatedly modifying a stable central flow.

## Liskov Substitution Principle (LSP)

The **Liskov Substitution Principle** says that an instance of a subtype should be usable wherever its parent type or interface is expected, without breaking the program’s correctness.

> A subtype should honor the behavior callers are entitled to expect from its type.

### Bird example: `fly()` versus `move()`

Suppose a `Bird` type exposes a `fly()` operation. A sparrow can fly, but an ostrich cannot. If an `Ostrich` subtype implements `fly()` by throwing an exception, code that expects a `Bird` to support flying cannot safely accept every bird.

One possible redesign is to expose a more general operation such as `move()`:

- An ostrich’s `move()` makes it run on the ground.
- A sparrow’s `move()` makes it fly.

Another option is to organize the types so that only birds capable of flying expose the flying behavior. The important point is that a type should not promise behavior through its contract that some of its subtypes cannot provide.

This applies to interfaces as well as inheritance: an interface defines a contract, and implementations should honor it. A caller should not need implementation-specific checks just to avoid an operation that the type appeared to promise.

### An empty method and its contract

An empty method is not automatically a violation. The key question is whether it meets the method’s expected outcome.

- A `sort()` method is expected to leave an array sorted. If it does nothing, it fails to meet that expectation.
- A `validate()` method may succeed by returning normally and fail by throwing an exception. If a particular implementation has no checks to perform, an empty body may be valid because returning normally means validation succeeded.

For example, if sedan and premium rides allow all payment methods, their payment-validation methods may have no checks to perform. If autos allow only cash, their validation should reject a non-cash payment, for example by throwing an exception.

**Key insight:** Judge an implementation by its contract and observable behavior—not by whether it contains code or merely avoids throwing errors.

When substituting one implementation for another, ask:

- Does the replacement support the operations callers are entitled to expect?
- Does it preserve the expected behavior of the contract?
- Does it force callers to add implementation-specific checks or exception handling?

**Key takeaway:** Subtypes and interface implementations must fulfill the behavior their shared type promises.

## Quick reference

| Principle | Remember | Use it to ask |
|---|---|---|
| **DRY** | Avoid duplicated knowledge or logic. | If this rule changes, is there one obvious place to update it? |
| **KISS** | Keep the code straightforward and readable. | Can someone understand the flow without combining lots of conditions mentally? |
| **YAGNI** | Build only what current requirements need. | Is this feature actually required now? |
| **SRP** | A class should have one reason to change. | Do these responsibilities belong together? |
| **OCP** | Be open to extension and closed to modifying stable code. | Can a new capability be added without changing the central flow? |
| **LSP** | Subtypes must honor the contracts of their shared type. | Can callers safely substitute one implementation for another? |

## Attachment: Week 5 - S1.pptx.pdf (SESSION_DECK)
Saved: `week-5-s1-pptx.pdf`

### Deck text
Week- 2

Backend Engineering
Pawan Panjwani
Launchpad

Backend Development
Design patterns and low
level design

Agenda
What is low level design ?
Key considerations in low level design
UML diagrams
Use case diagrams
Class diagrams
Low Level Design - Parking Lot

What is low level design
What is Low Level Design?
Definition: LLD involves detailing the system's components, their
relationships, and interactions. It is the blueprint for developers to write
code.
Focus: Classes, methods, data structures, algorithms, and their
interactions.
Objective: Translate high-level architecture into detailed design for
implementation.

Key Considerations of LLD
Requirements
Functional Requirements: What the system should do.
Non-Functional Requirements: Performance, security, scalability.

Design Principles
Design Principles
SOLID Principles: Ensure good object-oriented design.
DRY, KISS, YAGNI: Keep the design simple and efficient.
Design Patterns: Reusable solutions to common problems.

Key Design Principles
Solid Principles
DRY (Don’t repeat yourself)
KISS (Keep it simple, stupid)
YAGNI (You aren’t gonna need it)
Composition over Inheritance
Encapsulate what changes

Advanced Design Principles
Law of Demeter
Encapsulation
Polymorphism
Abstraction
Modularity
Separation of concerns
Cohesion and coupling

Design patterns - Categories
Structural design patterns - Deal with object composition.
Creational design patterns - Deal with object creation
mechanisms.
Behavioural design patterns - Deal with object interaction and
responsibility.

Design patterns - Categories
Structural design patterns - Deal with object composition.
Creational design patterns - Deal with object creation
mechanisms.
Behavioural design patterns - Deal with object interaction and
responsibility.

Creational Design Patterns
Singleton **
Factory **
Abstract factory **
Builder **
Prototype

Structural Design Patterns
Adapter **
Bridge **
Composite **
Decorator **
Facade
Flyweight
Proxy

Behavioral Design Patterns
Chain of responsibility **
Command **
Interpreter
Iterator **
Mediator
Momento
Observer **
State **
Strategy **

CDP - Builder pattern
The Builder Pattern is a creational design pattern used to construct complex objects
step by step. It allows you to create an object with different representations
(configurations) without having to specify the exact class of the object that is being
created.
Intent:
●

●

The builder pattern helps separate the construction of a complex object from its
representation. This allows the same construction process to create different
representations of an object.
It is particularly useful when objects have many optional components or
configurations and we want to avoid telescoping constructor anti-pattern (i.e.,
constructors with too many parameters).

CDP - Builder pattern

SDP - Adapter pattern
Definition: The Adapter Pattern is a structural design pattern that allows incompatible
interfaces to work together. It acts as a bridge between two interfaces, enabling them
to communicate with each other. The adapter converts one interface into another,
making the existing system compatible with new interfaces without modifying the
original code.
Intent:
●
●

The adapter pattern allows a class to work with an interface it wasnʼt originally
designed to work with by adapting one interface to another.
It is used when you need to integrate a new system into an existing one but donʼt
want to modify the original code.

SDP - Adapter pattern

SDP - Adapter pattern

SDP - Adapter pattern
Adapter pattern - Allow incompatible interfaces to work together.

BDP - Strategy pattern
The Strategy Pattern is a behavioral design pattern that defines a family of algorithms
and makes them interchangeable. This pattern allows a client to choose which algorithm
to use at runtime. The strategy pattern is useful when a class has multiple ways of
performing an operation, and you want to avoid using multiple conditional statements
(like if-else or switch).
Intent:
●
●

It defines a set of algorithms, encapsulates each one, and makes them
interchangeable.
It allows a class to delegate the responsibility of selecting an algorithm to a strategy
object.

BDP - Strategy pattern

BDP - Strategy pattern

Parking Lot
Design

Imagine how it looks like

Imagine how it looks like

Functional Requirements - Parking Lot
Ability to park and unpark the vehicles
Parking should be allocated closer to the entry and exit terminals
Supports different types of vehicles (Car, Bike, Truck, 2 wheeler)
Calculates parking fees based on the duration
Keeps track of available parking spots
Should not allow more vehicles than the capacity of the parking lot
Separate parking spots for - Handicapped parking, Compact cars, Large
vehicles, motorcycles
Parking fees can be paid using credit cards and cash

Important requirements
Parking lot system should be extensible and can be used for installation of
different parking lot systems.
Code modification should be minimal for the extension of the parking lot for
different categories

Actors in the system
Parking Lot System
Entry and Exit terminals
●

Printers

●

Payment processors

Parking Spot
Ticket
Database
Monitoring System
Vehicle

Got Questions?

Thank you

