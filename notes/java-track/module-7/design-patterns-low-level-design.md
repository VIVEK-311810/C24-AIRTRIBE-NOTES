# Design Patterns & Low Level Design

- Track: Backend - Java Track  |  Module: Module 7
- Speaker: Aashray
- Status: PAST

## Session notes (AI summary from Airtribe)

# Session Overview

This guide covers what design patterns are and why they’re useful, then works through two examples: **Singleton** for one shared instance and **Builder** for constructing objects with optional fields.  
It also covers lazy initialization, thread-safety trade-offs, immutability, and when each pattern fits.

## Design patterns: reusable approaches to recurring problems

A **design pattern** is a reusable way to structure code when similar design problems recur. It is not a complete solution for an entire product: the details of a flight-booking system and a messaging app may differ, while some underlying design challenges—such as organizing classes or accessing a database—may be similar.

> Design patterns are common solutions to common problems.

Think of **binary search** as an analogy: the underlying algorithm stays broadly the same, even when the data or search target changes. A design pattern similarly provides a familiar structure that you adapt to the problem at hand.

Patterns are useful because they:

- Give you a starting point instead of requiring you to invent an approach each time.
- Can save time in interviews when you recognize a relevant problem.
- Help you understand how principles such as DRY, KISS, and SOLID apply in practice.

There are many patterns, but a smaller group—roughly 8–10—comes up especially often in production work and interviews.

**Key insight:** The goal is not to memorize every pattern. Learn to recognize the problem a pattern addresses and when the pattern fits.

**Watch out:** A pattern does not automatically make code clean or correct. It still needs to suit the problem.

**Key takeaway:** Treat a pattern as a reusable starting structure, not a universal solution.

## Singleton: one shared instance

The **Singleton pattern** is intended to ensure that a class has one shared instance and provides a way for other code to access it. It can be useful when creating multiple instances would be wasteful or could lead to inconsistent behavior—for example, a shared file logger or a service that manages database access.

A motivating database example is a service handling about **5,000 requests per second**, where requests need user information. Creating a new database connection for every request can add connection-setup latency and put extra pressure on the database. Reusing a connection-related object avoids repeating that setup step.

### Basic lazy Singleton

A common lazy design creates the instance only when it is first requested:

```java
public class Singleton {
    private static Singleton instance;

    private Singleton() {
    }

    public static Singleton getInstance() {
        if (instance == null) {
            instance = new Singleton();
        }
        return instance;
    }
}
```

The first call creates the object; later calls return the stored reference.

The parts of the design solve different problems:

- **Private constructor:** Prevents ordinary outside code from calling `new Singleton()`.
- **Static instance field:** Provides one shared place to store the instance.
- **Public static accessor:** Lets callers obtain the instance without already having an object.

The Singleton class itself does **not** need to be declared `static`.

> The constructor is private to prevent outside construction; the accessor is static so callers can obtain the object without first having one.

### Eager versus lazy initialization

An **eager Singleton** creates its instance as part of class initialization, whether or not the application eventually uses it:

```java
class EagerSingleton {
    private static final EagerSingleton INSTANCE = new EagerSingleton();

    private EagerSingleton() {
    }

    public static EagerSingleton getInstance() {
        return INSTANCE;
    }
}
```

Eager initialization is convenient when all the information needed to create the object is already available. It is less suitable when creation depends on runtime input, such as credentials, or on work such as reading files or making network calls.

With **lazy initialization**, creation waits until the object is requested. That can avoid unnecessary work and allow creation to use information that becomes available only at runtime.

**Key takeaway:** Choose eager creation when setup is straightforward and needed up front; choose lazy creation when creation should wait for a request or runtime information.

## Singleton under concurrent access

The basic lazy implementation is **not thread-safe**. If two threads call `getInstance()` at the same time, both may see `instance == null` before either assigns a new object. Each can create an object, even though only one reference ultimately remains stored.

> The concern is how many objects were created—not just which reference is stored afterward.

### Synchronizing creation

A synchronized section lets only one thread at a time perform the protected check-and-create work. But if every call to `getInstance()` has to enter the synchronized section, later callers keep acquiring the lock even after the instance exists, which can add latency under contention.

**Double-checked locking** avoids that cost on the usual path:

1. Check for the instance before acquiring the lock. If it exists, return it.
2. If it appears absent, synchronize.
3. Check again inside the synchronized section. Another thread may have created it while this thread was waiting.
4. Create it only if it is still absent.

A safe Java version uses a `volatile` field:

```java
public class Singleton {
    private static volatile Singleton instance;

    private Singleton() {
    }

    public static Singleton getInstance() {
        if (instance == null) {
            synchronized (Singleton.class) {
                if (instance == null) {
                    instance = new Singleton();
                }
            }
        }
        return instance;
    }
}
```

The outer check avoids locking on later calls. The inner check prevents a waiting thread from creating a second object. In Java, `volatile` is needed here for safe publication when using double-checked locking.

**Key insight:** The outer check is for efficiency; the inner check is for correctness. Synchronization protects first creation, while later calls can avoid the lock.

### Scope and limits

Synchronization coordinates threads using the same lock **within one running Java process**. Separate application processes or servers have their own locks and can each create their own instance. A Singleton lock is therefore not a way to create one shared object across a distributed system.

A private constructor is also a design safeguard, not an absolute security barrier: advanced techniques such as reflection may bypass access restrictions. A class that supports cloning must guard against cloning into a second instance as well.

**Key takeaway:** A Java Singleton is generally a per-process design choice, and a lazy implementation must account for concurrent first calls.

## Builder: constructing objects with optional fields

The **Builder pattern** helps construct an object that has many fields—especially optional fields—without needing a separate constructor for every possible combination. It is also useful when the finished object should be immutable.

Consider an HTTP request with a required URL and optional body, timeout, redirect setting, and authentication token. Different callers may need different subsets of those optional values.

### Why not use many constructors or setters?

With optional fields, separate constructors multiply quickly. If there are \(n\) optional fields, there are up to \(2^n - 1\) non-empty combinations. For example, three optional fields yield seven possible non-empty combinations; four yield fifteen.

A single constructor with every possible parameter is also awkward: callers may need to pass `null` for unused fields, and positional arguments can be hard to read or easy to mix up.

Setters on the finished object make configuration convenient, but they also allow the object to change after construction. That may be undesirable for objects such as an order that should be locked after payment.

> The builder is the flexible, mutable preparation step; the object returned by `build()` is the finished object.

### How construction works

A typical Builder design uses two classes:

- The **main class** represents the finished object and does not expose setters for fields that should remain immutable.
- The **builder** holds values while the object is being assembled. It can require essential fields in its constructor and provide setters for optional ones.
- The builder’s `build()` method creates the main object and transfers the selected values into it.
- The main class’s constructor can be private so callers construct it through the builder.

A caller provides required values, sets whichever optional values are needed, and then calls `build()`. The builder can be changed during construction; those changes do not, by themselves, change an already-built object.

### Decide what can change after construction

Immutability is a design choice for each field:

- If a field should not change after construction, expose no setter for it on the main object.
- If a field is intended to change, expose a setter for that field.
- If no fields should change, expose no setters on the main object.

For example, an order’s delivery address might be fixed after creation while its contact phone number remains editable. In that design, the main object has no address setter but does have a phone-number setter. Because at least one field can change, the object is not fully immutable.

**Key insight:** The builder controls how values are selected during construction; the main class’s API determines what can change afterward.

**Key takeaway:** Use a Builder to manage optional-field combinations, and use the finished object’s API to enforce the intended mutability rules.

## Applying the ideas: persistence and practice

An order-editing window is a persistence and update-control concern, not a reason to keep an order only in one server’s memory or delay creating it in a database. Different servers may handle later requests, and a server failure could lose in-memory state. The system can persist the order, track when its edit window expires, and allow updates only while that window is open.

For getters and setters, the usual rule is simple: methods that operate on an ordinary object’s fields are instance methods. Static methods belong to the class rather than a particular instance; they are appropriate for static fields, which belong to the class.

Finally, understanding a pattern is different from implementing it unaided. Practise writing the patterns yourself so you can apply them without relying on a worked example.

**Key takeaway:** Keep persistence rules at the system level, use instance methods for per-object state, and practise implementing patterns rather than only recognizing their names.

## Quick reference

- **Design pattern:** Reusable structure for a recurring design problem; use it when it fits, not automatically.
- **Singleton:** Private constructor + shared static instance + public static accessor.
- **Eager Singleton:** Instance created during class initialization; can do unnecessary work if never used.
- **Lazy Singleton:** Create on first request; useful when setup depends on runtime information.
- **Thread-safe lazy Singleton:** Use double-checked locking with a `volatile` instance field in Java.
- **Singleton scope:** Synchronization is local to a process; it does not coordinate separate servers.
- **Builder:** Builder holds construction values; `build()` creates the finished object.
- **Optional-field combinations:** \(n\) optional fields have up to \(2^n - 1\) non-empty combinations.
- **Immutability:** No setters for fields that must not change; setters make those fields mutable.
- **Practice:** Implement patterns yourself to make their structures and trade-offs easier to recall.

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

