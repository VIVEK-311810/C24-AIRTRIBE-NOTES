# OOPS - IV

- Track: Backend - Java Track  |  Module: Module 6
- Speaker: Aashray
- Status: PAST

## Session notes (AI summary from Airtribe)

# Session Overview

These notes cover object relationships—association, aggregation, and composition—and how they differ from inheritance.  
They also explain when to combine inheritance with components, then apply the ideas to a learner-management system and its possible extensions.

## Object relationships: association, aggregation, and composition

These terms describe different ways objects relate to one another. The useful questions are: **Does one object use another temporarily, keep a reference to it, or own its lifecycle?**

**Association** is a use relationship: one object interacts with another without either object necessarily containing or owning the other. For example, a doctor may consult a patient. The patient can be passed to the doctor’s method for that interaction:

```text
Doctor.consult(patient)
Patient.visit(doctor)
```

By contrast, **aggregation** is a “has-a” relationship in which an object keeps a reference to another object, but the referenced object can exist independently. A cricket team may keep a list of players, but a player can continue to exist and join another team if the team is dissolved.

**Composition** is also a “has-a” relationship, but with strong ownership: the contained object’s lifecycle depends on the container. In the example model, a house has rooms, and those rooms exist as parts of that particular house. If the house is destroyed, its rooms no longer exist as part of it.

> **Association** means “uses”; **aggregation** means “has-a” with weak ownership; **composition** means “has-a” with strong ownership.

| Relationship | What to look for | Example |
|---|---|---|
| Association | An object uses another during an interaction | A doctor consults a patient |
| Aggregation | An object keeps a reference, but the other can exist independently | A team has players |
| Composition | The container strongly owns the contained object’s lifecycle | A house has rooms |

There is no special code keyword that distinguishes aggregation from composition. These are conceptual terms for discussing a design. In practice, they are often implicit in everyday code, and a particular example may be modeled differently depending on the system’s point of view.

**Key insight:** Don’t get stuck arguing over a label. Ask whether the objects merely interact, whether one keeps a reference to the other, and whether the referenced object has an independent lifecycle.

**Key takeaway:** Association is about interaction; aggregation and composition are “has-a” relationships that differ in ownership and lifecycle.

## Inheritance and composition: choosing a relationship

**Inheritance** models an **“is-a”** relationship: a penguin is a bird. A subclass inherits capabilities from its parent, so those capabilities should make sense for every subclass.

A common mismatch is putting `fly()` directly on a general `Bird` class. Crows and pigeons can fly, but penguins cannot. If `Penguin` extends `Bird`, it inherits an unsuitable capability. Overriding `fly()` does not solve the underlying modeling issue: flying is not valid for every bird.

One possible hierarchy separates the kinds of birds:

```text
Bird
├── FlyingBird
│   ├── Crow
│   └── Pigeon
└── NonFlyingBird
    └── Penguin
```

Another approach is to represent shared information or capabilities as separate components. For example, different bird classes could have a `BirdAttributes` object holding shared data such as color or food. A flying capability could likewise be represented separately and included only for birds that can fly.

```text
Crow       has BirdAttributes and a flying capability
Pigeon     has BirdAttributes and a flying capability
Penguin    has BirdAttributes
```

The key distinction is that inheritance shares behavior through a parent–child hierarchy, while composition builds an object from other objects or capabilities. In a broad sense, composition is often used to mean “has-a.” More precisely, if the component can exist independently, the relationship is aggregation; if its lifecycle depends on its owner, it is composition.

> Put a capability in a parent class only when it is valid for all of that class’s children.

Inheritance can be useful when a genuine hierarchy exists, and it can support runtime polymorphism—for example, referring to a `Dog` object through an `Animal` reference. But a hierarchy can become difficult to maintain if new requirements repeatedly force changes to its structure. Composition can make it easier to reuse a feature without imposing it on every class in a hierarchy.

The approaches are not mutually exclusive. A design might use inheritance for the broad relationship between birds and use a separate component for flying behavior.

**Key takeaway:** Use inheritance for a meaningful “is-a” relationship; use components for features that should be included only where they apply.

## Applying relationship concepts in design

Choosing between inheritance and composition depends on what the system needs. If two designs both satisfy the requirements, prefer the one that keeps the relationships clear and avoids unnecessary structure.

A useful rule for variants is:

- Use separate subclasses when the variants have genuinely different behavior or attributes.
- Use one class with a type or category field when the variants differ only by classification.

For example, `JavaLearner` and `NodeLearner` subclasses may be useful if they need different behavior. If their only difference is their specialization, a shared `Learner` class with a specialization field may be simpler.

Packages do not determine whether a design uses inheritance, aggregation, or composition. They organize related classes and support reuse through appropriate visibility and imports.

Similarly, having a built-in type such as Java’s `String` as a field does not, by itself, establish a meaningful domain-level aggregation or composition relationship. The important modeling decisions usually concern the entities created to represent the application’s domain.

A class can also contain a reference to another object of its own type. For example, a linked-list `Node` can refer to the next `Node`. This is a self-referential or recursive type; it does not, by itself, imply a separate relationship such as inheritance.

**Key insight:** Use the relationship concepts to clarify a design, not as labels that every field or method call must receive.

**Key takeaway:** Choose the simplest relationship model that fits the domain, and add structure when the requirements justify it.

## Learner-management system: core model

The design exercise was a small Airtribe learner-management system in Java. It brings together entities, relationships, and the choices around inheritance and composition.

The stated requirements include:

- **Learners:** Support Node.js and Java learners. Each learner has a unique ID, name, and course-specific XP. Learners can be assigned to a cohort, and the system can calculate and display their XP.
- **Courses:** Create courses with a specialization, such as Node.js or Java, and a delivery mode: online or offline.
- **Cohorts:** Create cohorts, enroll learners, assign an instructor, and calculate the cohort’s average learner XP.
- **Instructors:** Create instructors with a unique ID and name.
- **Display:** Show details for learners, instructors, courses, and cohorts.

One implementation used a `Learner` with a name, ID, XP, and course; an `Instructor` with a name and ID; a `Course` with a type and specialization; and a `Cohort` containing a list of learners and an instructor. The cohort calculated average XP by summing the learners’ XP and dividing by the number of learners. It checked that the learner list was non-empty before calculating, avoiding division by zero.

The example program followed this sequence:

1. Create learners with their course, name, ID, and XP.
2. Create an instructor.
3. Put the learners into a list.
4. Create a cohort using the list and instructor.
5. Calculate the cohort’s average XP.
6. Display learner details, including course details.

This is one valid model for the stated requirements, not the only possible one.

**Key takeaway:** Start by identifying the domain entities and the relationships the requirements actually need; then implement the behavior around those relationships.

## Extending the learner-management design

Design choices can change as requirements grow. A simple `Course` with a type and specialization may be sufficient initially. If online and offline courses later need different details—for example, an online course needs a meeting link while an offline course needs an address—the model may need separate `OnlineCourse` and `OfflineCourse` types, with shared properties kept in a common `Course` type.

The same reasoning applies to learners. If every learner must be either a Java learner or a Node.js learner, an abstract `Learner` could hold shared behavior such as XP calculation or displaying common details. Specialized learner types could then provide their own attributes or behavior. If the specialization is just a category and behavior is otherwise the same, a type field may be simpler.

Shared fields can also suggest a common parent. For example, both learners and instructors have an ID and a name, so a `Person` class could hold those fields, with `Learner` and `Instructor` extending it. Their role-specific information would stay in their own classes. For a small exercise, duplicating a couple of fields may be adequate; the value of the shared abstraction depends on the design’s needs.

The model may also need to change if the scope expands. A cohort with one instructor is enough for the basic requirements. If cohorts later contain multiple subjects and different instructors teach different subjects, the system needs a richer model for those relationships.

> Start with what the requirements need today, but revisit the model when new requirements make the current structure awkward.

**Key takeaway:** Design for the stated scope, then refactor when new behavior or relationships justify a more extensible model.

## Quick reference

- **Association:** One object uses another during an interaction; neither needs to contain the other.
- **Aggregation:** “Has-a” with weak ownership; the referenced object can exist independently.
- **Composition:** “Has-a” with strong ownership; the contained object’s lifecycle depends on its owner.
- **Inheritance:** Use for “is-a” relationships and capabilities valid for every subclass.
- **Composition / components:** Use to add reusable data or capabilities without forcing them into a class hierarchy.
- **Subclasses vs. type field:** Use subclasses for meaningful behavior or attribute differences; use a type field for classification alone.
- **Average XP:** Sum learner XP and divide by learner count; check that the collection is non-empty.
- **Packages:** Organize classes; they do not define the relationship between objects.

## Attachment: dp.pdf (SESSION_DECK)
Saved: `dp.pdf`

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

