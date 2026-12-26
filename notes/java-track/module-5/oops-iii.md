# OOPS- III

- Track: Backend - Java Track  |  Module: Module 5
- Speaker: Aashray
- Status: PAST

## Session notes (AI summary from Airtribe)

# Session Overview

These notes cover inheritance and polymorphism through an employee payroll example, then build toward abstract classes and interfaces.  
They explain when subclasses must provide behavior, how interface default-method conflicts are resolved, and how to choose between a class and an interface.

## Inheritance and polymorphism: the payroll example

**Inheritance** lets related classes share fields and behavior through a parent class. In the payroll exercise, `Employee` stores common information—name, ID, and base salary—and provides shared operations such as `calculatePay()` and `displayInfo()`.

`FullTimeEmployee` and `PartTimeEmployee` extend `Employee` but use different pay rules:

- A full-time employee adds a bonus, so its pay is base salary plus bonus.
- A part-time employee’s pay is hours worked multiplied by hourly rate.
- The constructors initialize both the shared employee details and each subtype’s additional data.

The activity was to create one employee of each type, store both in an `Employee[]`, and loop through the array to display their information and pay. The full-time employee also had an overloaded `displayInfo(boolean showBonus)` method so callers could choose whether the bonus appears.

**Overloading** means using the same method name with different parameter lists. The call’s arguments determine which overload is selected. Thus, `displayInfo()` and `displayInfo(boolean showBonus)` are overloaded methods.

**Overriding** means a subclass provides its own implementation of an inherited method. Here, the employee types can override `calculatePay()` to apply their own pay rules.

**Polymorphism** appears when the array stores different employee objects through the shared `Employee` type. Calling an overridden method through an `Employee` reference uses the implementation belonging to the object’s actual runtime class.

> The reference tells you what type of operation is available; the object’s runtime class determines which overridden implementation runs.

The overloaded `displayInfo(boolean)` method is not itself an example of runtime polymorphism: overload selection depends on the arguments at the call site. The overridden `calculatePay()` method demonstrates runtime polymorphism. If `Employee.displayInfo()` calls `calculatePay()`, displaying an employee from the array can still use the employee subtype’s pay calculation.

**Key takeaway:** Use a shared parent type to handle related objects uniformly, and override methods when each subtype needs different behavior.

## `super` and inherited methods

In a child class, **`super`** refers to the immediate parent. It can be used to call a parent constructor or a parent method. If a child overrides `displayInfo()`, calling `super.displayInfo()` invokes the parent implementation.

Calling `displayInfo()` directly inside the child’s own `displayInfo()` instead calls the child method again, causing recursion.

In a multilevel chain such as `A → B → C`, `super` in `C` refers to `B`; Java has no `super.super` syntax. If `B` does not override a method, normal method lookup can find the inherited implementation from `A`.

**Watch out:** Inside an overriding method, use `super.methodName()` when you mean to call the parent implementation—not the method name by itself.

**Key takeaway:** `super` accesses the immediate superclass; ordinary method lookup can continue higher up the inheritance chain when needed.

## Abstract classes and abstract methods

An **abstract class** provides a shared foundation for related subclasses but cannot be instantiated directly. It can still contain fields, constructors, and implemented methods. A subclass can inherit that shared state and behavior while providing more specific behavior of its own.

Use an **abstract method** when the parent class can specify that an operation is required but cannot provide one implementation that makes sense for every subtype. An abstract method has no body and ends with a semicolon:

```java
abstract double area();
```

For example, `Circle`, `Square`, and `Rectangle` can all be treated as shapes, but their area calculations differ. A `Shape` class can require each concrete subtype to provide its own `area()` implementation while also offering shared behavior:

```java
abstract class Shape {
    abstract double area();

    void displayInfo() {
        System.out.println("This is a shape.");
    }
}

class Circle extends Shape {
    private final double radius;

    Circle(double radius) {
        this.radius = radius;
    }

    @Override
    double area() {
        return Math.PI * radius * radius;
    }
}
```

`displayInfo()` is a regular method, so `Circle` may inherit it as-is or override it. `area()` is abstract, so every concrete subclass must implement it. A subclass may leave an abstract method unimplemented only if that subclass is also declared abstract.

Abstract classes can have constructors even though they cannot be instantiated directly: a subclass invokes the parent constructor to initialize inherited state.

> If every concrete child must define the behavior, declare the method abstract. If the parent’s implementation is suitable to inherit, use a regular method.

An abstract class does not have to declare abstract methods. It can be abstract simply to prevent direct instantiation while providing shared fields or implemented methods to its subclasses. Java does not allow variables or fields to be declared `abstract`.

**Key takeaway:** An abstract class can share state and reusable behavior while requiring concrete subclasses to supply the operations that vary.

## Interfaces as contracts

An **interface** describes behavior that a class agrees to provide. In the basic contract model, it declares method signatures, and an implementing class supplies their implementations.

```java
interface Shape {
    void draw();
    double area();
}

class Circle implements Shape {
    @Override
    public void draw() {
        // Provide the drawing behavior.
    }

    @Override
    public double area() {
        // Provide the area calculation.
        return 0.0;
    }
}
```

Interface methods without bodies are implicitly `public abstract`, so the implementations in a class must be public. A concrete class that does not implement all inherited abstract methods must itself be declared abstract.

An interface is not a class: it cannot be instantiated directly and has no constructor. It also cannot hold per-object instance state. Its fields are constants (`public static final`), not individual properties that vary from one object to another. A class implementing an interface is still a normal class and can have its own fields, constructors, and methods.

A class uses `extends` to inherit from a class and `implements` to satisfy an interface contract. Java allows a class to extend only one class but to implement multiple interfaces.

If multiple interfaces declare the same abstract method, one matching implementation in the class can satisfy both declarations. If their method signatures differ, the class must implement each required method.

**Key takeaway:** Use an interface to describe a contract a class can adopt alongside its class inheritance.

## Default methods and conflicts

A **default method** is an interface method with a body. A class can use that implementation without overriding it, or provide its own version.

```java
interface Vehicle {
    default void start() {
        System.out.println("Starting");
    }

    String name();
}

class Bike implements Vehicle {
    @Override
    public String name() {
        return "Bike";
    }
}
```

Here, `Bike` must implement `name()`, but it can inherit `start()`.

If two unrelated interfaces provide default methods with the same signature, Java does not choose between them automatically. The implementing class must override the method and resolve the conflict. It can provide custom behavior, delegate to one interface’s implementation, or call both in an explicit order.

```java
interface Camera {
    default void turnOn() {
        System.out.println("Camera on");
    }
}

interface Phone {
    default void turnOn() {
        System.out.println("Phone on");
    }
}

class Smartphone implements Camera, Phone {
    @Override
    public void turnOn() {
        Camera.super.turnOn();
        Phone.super.turnOn();
        System.out.println("Smartphone ready");
    }
}
```

`Camera.super.turnOn()` and `Phone.super.turnOn()` explicitly call the respective interface defaults. A default method is an instance method, so it is not called with static-call syntax such as `Camera.turnOn()`.

If a superclass provides a method that matches an interface default method, the inherited class method takes precedence over the interface default. If one interface extends another and the child interface provides the more specific default, that more specific default takes precedence.

> When unrelated interface defaults conflict, Java makes the implementing class choose the behavior and its order.

**Key takeaway:** Default methods provide reusable interface behavior, but conflicting defaults must be resolved explicitly.

## Choosing between an abstract class and an interface

Use an **abstract class** when related types need shared instance state, initialization, or a shared base implementation. For example, if circles and rectangles each have an individual `color` property, a common abstract class can hold that property and initialize it.

Use an **interface** when you want to describe a contract without shared per-object state. A class can implement multiple interfaces, which is useful when it needs to satisfy several behavior contracts while extending one class.

Interfaces can include default behavior, but a default method is not a reason by itself to choose an interface when the design needs shared instance fields.

| Choose… | When… |
|---|---|
| Abstract class | Related classes share instance state, constructors, or a common base implementation. |
| Interface | You need to specify a contract that a class can adopt, potentially alongside other interfaces. |

**Key takeaway:** Prefer an abstract class for shared state and a common base; prefer an interface for a contract that types can implement.

## Quick reference

- **Overloading:** Same method name, different parameter lists; selected based on the call’s arguments.
- **Overriding:** A subclass supplies its own version of an inherited method.
- **Runtime polymorphism:** An overridden method call uses the implementation for the object’s actual runtime class.
- **Abstract method:** Declares required behavior without a body; every concrete subclass must implement it.
- **Abstract class:** Cannot be instantiated directly; can provide fields, constructors, and implemented methods.
- **Interface:** Describes a contract; a class uses `implements` and supplies required methods.
- **Default-method conflict:** The class must override the conflicting method; use `InterfaceName.super.method()` to call a specific interface default.
- **`super`:** Refers to the immediate parent; it does not support `super.super`.

