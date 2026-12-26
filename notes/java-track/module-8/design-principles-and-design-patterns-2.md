# Design Principles And Design Patterns - 2

- Track: Backend - Java Track  |  Module: Module 8
- Speaker: Aashray
- Status: PAST

## Session notes (AI summary from Airtribe)

# Session Overview

These notes cover creational design patterns: how **Singleton**, **Builder**, **Factory**, and **Abstract Factory** solve different object-creation problems.  
Examples include notification services and a pizzeria backend, followed by a practical look at copying lists and protecting built objects from mutation.

## Creational patterns: choosing the right tool

Creational patterns organize how objects are created. They can seem similar because they all involve construction, but each addresses a different need:

- **Singleton:** provide one shared instance.
- **Builder:** assemble a complex object from required and optional choices.
- **Factory:** centralize a defined way of creating objects.
- **Abstract Factory:** create a compatible family of related objects.

> Choose the pattern based on the creation problem—not just because an object needs to be created.

**Key insight:** Common settings do not necessarily mean you should share one object. A factory can create multiple objects from the same standard setup, while a Singleton is specifically about one shared instance.

**Key takeaway:** Decide whether you need one shared object, flexible construction, centralized creation, or a consistent family of objects.

## Singleton: one shared instance

A **Singleton** is used when an application should use one shared instance of a class. For example, a single-restaurant app might keep one `Pizzeria` instance containing the shop name, currency, and delivery radius.

A typical structure:

- Keep the constructor private so other code cannot create instances directly.
- Store the instance in a static field.
- Provide a public accessor that returns the shared instance.

The settings can be predefined or supplied when the instance is first created. If using a lazy “create it if it is null” approach, creation may need synchronization in a multithreaded environment.

> A Singleton controls how many instances exist; it is not simply a place to put configuration.

The pizzeria example assumes one shop and therefore one configuration. The Singleton itself does not make its fields immutable: whether settings can change depends on how the class is designed.

**Key takeaway:** Use a Singleton when the requirement is one shared instance—not merely because several parts of the application need similar settings.

## Builder: constructing an object with many choices

A **Builder** helps construct an object that has required fields plus optional choices. It keeps callers from having to supply every possible value in one long constructor call.

For a custom pizza:

- **Required:** size and crust.
- **Optional:** extra cheese, toppings, spicy level, and gluten-free.

In the described design, the builder receives the required size and crust in its constructor. Optional values are set separately, and `build()` returns a `Pizza` created from the builder’s current values.

> Required choices belong in the builder’s constructor; optional choices can be set as needed before building.

A Builder is a good fit when many values vary from one object to another. By contrast, a fixed factory setup is less suitable when each caller needs extensive customization.

**Key takeaway:** Use a Builder when you need to assemble a complex object from required fields and optional, variable choices.

## Factory: centralizing object creation

A **Factory** centralizes object creation. Callers request the kind of object they need; the factory handles how to construct it. This is especially useful when construction involves several parameters, configuration values, or setup steps.

> Ask the factory for the object you need; don’t make every part of the application know how to assemble it.

### Example: notification services

An e-commerce application might send notifications about stock changes, orders, or subscriptions using email, SMS, or push notifications. A common design is to give each notifier a shared interface, such as `send`, while each notifier type provides its own implementation.

A factory can:

1. Accept a requested notifier type, such as a string or enum.
2. Construct the corresponding email, SMS, or push notifier.
3. Return the object so the caller can use its `send` method.

The factory can keep configuration details in one place. An email sender, for example, might require sender details, SMTP settings, or IP rules; an SMS sender might need a sending number and provider configuration. Callers can focus on using the returned notifier rather than handling all those setup details.

The factory does **not** have to return the same object every time. Different flows may need separate sender objects with different configurations. The goal is centralized construction, not forced instance sharing.

The same idea applies to other applications. If a Tiffin needs many parameters, a factory can manage its construction rules so that callers do not each need to know every parameter or risk supplying inconsistent values.

### Example: preset pizzas

A pizza factory can provide predefined recipes, reusing a Builder for the detailed construction:

- **Margarita:** medium size, thin crust, extra cheese; the example also specified no toppings and spicy level 0.
- **Pepperoni:** medium size, thick crust, extra cheese, and spice level 2.
- **Veggie:** identified as a preset option, but no full recipe was specified.

The factory selects the recipe; the Builder handles the step-by-step construction.

### Factory versus Singleton

- A **Factory** centralizes how objects are created. It may return a new object each time.
- A **Singleton** provides one shared instance.

A factory method may be called a **static factory method** when it is provided as a static method. The key idea here is still centralized object creation.

**Watch out:** Reusing construction settings does not mean reusing the same object. For example, two emails can use the same standard sender configuration while remaining separate email objects.

**Key takeaway:** Use a Factory when callers need objects created through a centralized, defined setup without knowing all the construction details.

## Abstract Factory: creating compatible families of objects

An **Abstract Factory** provides a common way to create a family of related objects. The factory keeps the objects compatible by ensuring they come from the same family.

> The factory does not just create one component; it helps ensure a whole set of related components belongs together.

### Example: platform-specific UI

Suppose an application needs buttons, checkboxes, and text fields for Mac and Windows.

- Define shared interfaces for `Button`, `Checkbox`, and `TextField`.
- Implement each interface for each platform, such as `MacButton` and `WindowsButton`.
- Define a `UIFactory` interface with methods to create each component.
- Implement a `MacUIFactory` and a `WindowsUIFactory`.

A login form can receive a `UIFactory` and ask it for all the components it needs. A `MacUIFactory` supplies Mac components; a `WindowsUIFactory` supplies Windows components. The form uses the components through their shared interfaces without needing to know their concrete platform classes.

Passing individual components into the form could allow an incompatible mix. Passing one factory lets the form request all its components from the same family.

### Example: pizzeria meal combos

A meal factory can create a matching pizza-and-side combination:

- **Italian combo:** Margarita pizza and garlic bread.
- **Mexican combo:** Pepperoni pizza and nachos.

The caller chooses a meal factory, then asks it for the pizza and side. The caller does not assemble the pair independently.

The same pattern can be used in a login form: the form receives a factory, then requests its button, checkbox, and text field from that factory.

### Extending a family

A new platform or theme can be added by implementing the same factory interface. For example, a `LinuxUIFactory` can create Linux-specific components while the form continues to depend only on the common interface.

**Key insight:** Abstract Factory is useful when several related products must be created together and you want to avoid mixing incompatible variants.

**Key takeaway:** Use an Abstract Factory when you need a matching family of objects rather than one independently chosen object.

## Copying objects and protecting mutable lists

A copy can separate changes made through one object from changes made through another, but the degree of separation depends on what is copied.

- A **shallow copy** creates a new outer object, but may still share references to objects nested inside it.
- A **deep copy** copies the object and its nested contents, so changes to the copied structure do not affect the original structure.

For a list, a shallow copy can isolate changes to the list structure—such as adding or removing entries—while still sharing the objects stored inside it. A deep copy is needed if those nested objects must be independent too.

### Protecting pizza toppings

If a pizza and its Builder refer to the same mutable toppings list, changing that list through either reference can affect what the other sees.

In Java, `Collections.unmodifiableList(list)` creates an **unmodifiable view**, not a defensive copy. Code using that view cannot modify the list through that reference, but changes made through another reference to the underlying list can still appear in the view.

**Watch out:** An unmodifiable view does not protect the list from changes made elsewhere.

To give the built pizza its own stable snapshot, copy the list before wrapping it, or use an API that creates an unmodifiable copy. The pizza also needs to avoid exposing setters or other mutable references if it is to be effectively immutable.

A deep copy gives the recipient a separate copy to work with; it does not, by itself, make that copy read-only.

**Key takeaway:** When storing mutable data such as a list, decide whether you need a shallow copy, a deep copy, or an unmodifiable view—and don’t treat those as interchangeable.

## Quick reference

- **Singleton:** one shared instance.
- **Builder:** complex object with required and optional, potentially variable values.
- **Factory:** centralized creation of objects through a defined setup; may create multiple instances.
- **Abstract Factory:** creation of a compatible family of related objects.
- **Shallow copy:** new outer object; nested references may still be shared.
- **Deep copy:** nested contents are copied too.
- **Java `Collections.unmodifiableList(list)`:** read-only view of the list, not necessarily a defensive copy.

## Attachment: Week 3 Session 2 - BEL_ Pawan backend dev Java.pptx (2).pdf (SESSION_DECK)
Saved: `week-3-session-2-bel-pawan-backend-dev-java-pptx-2.pdf`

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

