# Design Principles - II

- Track: Backend - Java Track  |  Module: Module 7
- Speaker: Aashray
- Status: PAST

## Session notes (AI summary from Airtribe)

# Session Overview

The notes cover the **Interface Segregation Principle (ISP)** and **Dependency Inversion Principle (DIP)**, including how to distinguish “has-a” from “is-a” relationships.  
They then apply object-oriented design to a food-court billing system, focusing on entities, discount rules, bill calculation, receipt formatting, and choosing an appropriate level of modularity.

## Interface Segregation Principle (ISP)

An **interface** defines a contract: it specifies operations that implementing classes must provide. A class can implement multiple interfaces.

The **Interface Segregation Principle** says:

> Clients should not be forced to depend on interfaces they do not use.

An interface that groups many unrelated operations is often called a **fat interface**. If a class needs only some of those operations, it may be forced to provide meaningless implementations or reject unsupported operations.

> Give each class only the capabilities it actually needs to provide.

### Example: workers

Suppose a `Worker` interface requires methods to work, eat, and sleep:

- A human worker can support all three.
- A robot worker can work, but does not eat or sleep.

Instead of making both classes implement the same broad interface, split it into smaller contracts:

- `Workable` — work
- `Eatable` — eat
- `Sleepable` — sleep

A human worker can implement all three interfaces, while a robot worker implements only `Workable`.

**Watch out:** With a fat interface, code might call `eat()` on a robot worker. That can result in an unsupported operation or a runtime failure.

**Key insight:** Small, focused interfaces let classes implement only the operations they genuinely support.

**Key takeaway:** Split broad interfaces when different classes need different subsets of their operations.

## Dependency Inversion Principle (DIP)

The **Dependency Inversion Principle** is about how modules depend on one another. Instead of making a module depend directly on a specific implementation, have it depend on an **abstraction**—a shared interface or contract. Different implementations can then be substituted behind that abstraction.

> The goal is to make it possible to swap an implementation without rewriting the code that uses it.

The modules still communicate; the difference is that they communicate through a contract rather than relying on each other’s concrete details.

### Example: a switch and its devices

A switch designed specifically for a light bulb is tightly coupled to that bulb. Reusing it to control a fan or air conditioner could require changing the switch itself.

A more flexible design uses a shared `Switchable` contract:

- `Switchable` provides `turnOn` and `turnOff` operations.
- Bulbs, fans, and air conditioners implement that contract.
- A smart switch operates on any `Switchable` device it receives.

The switch can then control a device without knowing whether it is a bulb, fan, or air conditioner.

### Example: changing database implementations

Suppose a user repository performs operations such as `getUser`, `createUser`, `updateUser`, and `deleteUser`. If it depends directly on MySQL-specific code, changing to PostgreSQL may require changes throughout the repository.

Instead:

1. Define a storage interface with the user operations the repository needs.
2. Have MySQL and PostgreSQL implementations satisfy that contract.
3. Make the repository depend on the interface.
4. Supply the desired implementation when configuring the application.

The repository can keep using the same contract while the underlying database changes. The same idea can support shared application logic for merchants that use different databases.

### DIP and the Open–Closed Principle

These principles address different concerns:

- **DIP** focuses on how modules interact: depend on an abstraction so implementations can be substituted.
- **Open–Closed Principle (OCP)** focuses on extending behavior without modifying existing code. For example, adding a crypto payment method alongside UPI, credit card, or net banking should not require rewriting the existing payment module.

**Key insight:** Depend on the abstraction that describes what a component needs, rather than on a particular tool or implementation.

**Key takeaway:** Use shared contracts to reduce tight coupling and make implementations easier to replace.

## “Has-a” and “is-a” relationships

A **has-a relationship** describes one thing using, containing, or referring to another. An **is-a relationship** describes a subtype: one kind of thing is a more specific form of another.

In the smart-switch example, a switch can operate a device, but it is not itself a device. The two concepts interact, but that does not mean one should inherit from the other.

> Don’t look for a parent–child relationship where the concepts are separate things that interact.

**Key takeaway:** Use inheritance for a genuine subtype relationship, not merely because two things are connected.

## Designing the food-court billing system

A useful way to approach a design problem is to start with its smallest meaningful entities, then build toward the required behavior. Once you have a reasonable design, check whether responsibilities are mixed together and whether likely changes will be difficult to accommodate.

> Start with the smallest entities in the problem; grow the design toward the required outcome.

### Requirements and core entities

The example system has these requirements:

- A **menu item** has a name and a price.
- An **order** is a list of menu items and can calculate its subtotal.
- Tax is a flat **5% of the subtotal**, calculated before any discount.
- Several offers may be available, but only the **single best offer** is applied; offers are not stacked.
- A receipt shows each item’s name and price, the subtotal, the applied discount and offer name, the tax, and the final total.
- Amounts are displayed to two decimal places.
- Building the receipt text and sending it somewhere are separate jobs, so the same receipt can be printed to the console now and sent to a file later.

The example menu has a burger priced at 150, cola at 60, and pizza at 400. An order can be represented by adding an item repeatedly—for example, two burgers and three colas.

### Discount rules

A **discount rule** can calculate a discount amount for a given subtotal. Each rule can also have a name, which lets the bill identify the offer that was selected.

Examples include:

- **Percentage discount:** Apply a configured percentage, such as 10%, to the subtotal.
- **Threshold-based flat discount:** Apply a configured fixed amount, such as 150 off, when the subtotal meets a threshold such as 1,000; otherwise, the discount is zero.

Representing rule details as configurable data avoids hardcoding every named promotion. Additional discount types, such as loyalty or student offers, can be added by implementing the discount-rule contract.

### Selecting the best offer and calculating the bill

The bill calculator can evaluate the available discount rules with a straightforward maximum-selection approach:

1. Get the order subtotal.
2. Calculate tax as 5% of that subtotal.
3. Start with a best discount of zero and no selected rule.
4. Evaluate each discount rule for the subtotal.
5. If a rule gives a larger discount than the best one so far, record its amount and name.
6. Create a bill containing the order items, subtotal, selected offer name, discount amount, and tax.

This is the same basic pattern as finding the maximum value in a list: compare each candidate with the best result found so far.

For the example order of two burgers and three colas:

- Subtotal: `2 × 150 + 3 × 60 = 480`
- Tax: `5% × 480 = 24`
- A 10% festive offer would give a discount of `48`.
- A 150-off offer requiring a subtotal of at least 1,000 would not apply.
- If the festive offer is selected, the total is `480 + 24 − 48 = 456`.

### Bill and receipt formatting

The **Bill** holds the result of the calculation, including the items and billing details. It can expose those details for other components to use.

A **Bill formatter** has a narrower responsibility: it reads the bill and produces a receipt string. It does not calculate tax or select discounts. Sending that string to a destination—such as the console or a file—is a separate responsibility.

A typical flow is:

1. Create menu items and the available discount rules.
2. Create a bill calculator configured with those rules.
3. Create an order and add items.
4. Calculate the bill.
5. Format the bill as a receipt and send it to the desired destination.

### Choosing how modular the design should be

There is no single correct level of modularity. Choose based on the requirements and the likely points of change.

- For a single fixed tax rate, a separate tax module may be unnecessary.
- If tax rules vary by item—for example, some items are taxed at 5% and others at 18%—a tax calculator may need the order’s items rather than just the subtotal.
- If new discount types are expected, making discounts extensible is more important.
- A separate receipt formatter helps when receipt formatting or destinations may change, though it may be reasonable to defer it if formatting is not central to a smaller first version.

A system could represent tax and discount information as objects and put their calculations in separate modules. For a simpler version, those calculations or values could remain simpler. The choice depends on the scope and time available; avoid creating a separate module for everything by default.

**Key insight:** Prioritize modularity around the core requirements and likely points of change; keep fixed, simple parts simple.

**Key takeaway:** Separate calculation, data, and presentation responsibilities where the requirements or expected changes justify it.

## Quick reference

- **ISP:** Clients should not depend on operations they do not use. Split fat interfaces into focused contracts.
- **DIP:** Depend on abstractions, not specific implementations, when implementations may need to be replaced.
- **Has-a vs. is-a:** Interaction or containment does not automatically imply inheritance.
- **Discount selection:** Evaluate available rules and apply only the single best offer.
- **Tax in the billing example:** `tax = 5% × subtotal`, calculated before discount.
- **Receipt design:** Keep bill calculation separate from receipt formatting and output destination.
- **Designing under time constraints:** Start with the smallest useful entities, then prioritize modularity based on requirements and likely change.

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

