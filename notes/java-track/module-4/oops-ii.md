# OOPS -II

- Track: Backend - Java Track  |  Module: Module 4
- Speaker: Aashray
- Status: UPCOMING

## Session notes (AI summary from Airtribe)

# Session Overview

These notes cover Java inheritance: when to use it, how it works across class hierarchies, and why Java does not allow a class to extend multiple classes.  
They also explain access modifiers, constructor chaining with `this` and `super`, method overriding, and runtime polymorphism.  
The final sections cover shallow versus deep copies and when imports are needed.

## Inheritance: Reuse and model genuine relationships

**Inheritance** lets a child class reuse accessible fields and methods from a parent class. The parent is also called a **superclass**; the child is a **subclass**.

Inheritance can reduce duplication. If cars, bikes, and trucks share features such as a brand or a `move()` method, those features can live in a common `Vehicle` class. Each child can still add features of its own—for example, a car’s number of doors.

In Java, use `extends` to declare the relationship:

```java
class Car extends Vehicle {
    // Car-specific members
}
```

A `Car` can use the accessible members defined in `Vehicle` without defining them again. Inheritance is a language relationship, not literal copy-and-paste.

Inheritance can also form a chain:

```java
class ElectricCar extends Car {
    // Electric-car-specific members
}
```

If `Car` extends `Vehicle`, an `ElectricCar` can use accessible features from both `Car` and `Vehicle`.

> Think of inheritance as a conceptual “copy” of the parent’s usable features into the child—but it is a language relationship, not literal copy-and-paste.

### Use the “is-a” test

Read `extends` as **“is a.”** A car is a vehicle; an electric car is a car. Those are sensible relationships.

Sharing an attribute is not enough to justify inheritance. A washing machine may have a brand, but it is not a vehicle. Making `WashingMachine` extend `Vehicle` just to reuse a `brand` field would also give it vehicle-specific concepts, such as an engine, that do not belong in its model.

This test also helps when deciding whether two types should have a shared parent: base the decision on whether the relationship is genuinely “is-a,” not merely on whether they share a field.

### Why inheritance is useful

- **Reuse:** Define common fields and methods once.
- **Modeling:** Represent genuine hierarchies, such as `Dog` being an `Animal`.
- **Extensibility:** Let child classes add their own members or override inherited behavior.

**Key insight:** Put shared behavior and data in a parent class only when the child is genuinely a kind of that parent.

**Key takeaway:** Use inheritance for a real “is-a” relationship, not just to share code.

## Inheritance types and Java’s multiple-inheritance rule

Common inheritance structures include:

- **Single inheritance:** One parent class and one child class.
- **Multilevel inheritance:** A chain, such as `Vehicle` → `Car` → `ElectricCar`.
- **Hierarchical inheritance:** One parent with multiple children, such as `Vehicle` with `Car`, `Truck`, and `Bike`.
- **Multiple inheritance:** One child with more than one parent class.

Java supports single, multilevel, and hierarchical inheritance for classes. A Java class cannot extend multiple classes.

### Why multiple inheritance can be ambiguous

Imagine classes `A` and `B` both define a `move()` method, and `C` inherits from both:

```text
A: move() → prints "hello"
B: move() → prints "world"
C: inherits from A and B
```

If a `C` object calls `move()`, which implementation should run? This is one form of the **diamond problem**. Java avoids this kind of ambiguity by disallowing multiple inheritance of classes—not by allowing it only when a particular hierarchy happens to be conflict-free.

A hierarchy might seem safe at first if only one parent defines a particular method. But if the other parent later adds a method with the same signature, that change could create a conflict for classes inheriting from both. This can make changes harder to predict and maintain.

Methods with different parameter lists can be distinguished as overloads. A method’s signature is based on its name and parameter types, not its return type; two methods cannot be distinguished solely by giving them different return types.

**Watch out:** Java’s rule applies to classes even if a specific combination of parents currently has no conflicting methods.

Java classes can implement multiple interfaces; interface behavior, including default methods, is a separate topic.

**Key takeaway:** Java classes have one direct superclass; multiple inheritance of classes is disallowed to avoid ambiguity and maintenance problems.

## Access modifiers and inherited members

An **access modifier** controls where a class’s fields and methods can be used. Inheritance does not bypass these rules: a subclass cannot directly access a parent’s `private` members.

| Access level | Same class | Same package | Subclass in another package | Unrelated class in another package |
|---|---:|---:|---:|---:|
| `public` | Yes | Yes | Yes | Yes |
| `protected` | Yes | Yes | Yes, subject to Java’s cross-package rules | No |
| package-private (no modifier) | Yes | Yes | No | No |
| `private` | Yes | No | No | No |

A useful summary is:

> **`protected` = package access, plus access from subclasses.**

For a subclass in a different package, `protected` access is not unrestricted access through any object of the parent class. Java applies additional receiver-type rules. `protected` does not mean “available to everyone.”

A class can keep a field private while exposing methods such as getters and setters. Other code can then work with the data through those methods without directly accessing the field.

**Watch out:** A child cannot directly access a parent’s `private` field or method. `super` does not bypass access control.

**Key takeaway:** Choose visibility deliberately; `protected` extends access to subclasses, while `private` remains restricted to the declaring class.

## Constructors: `this(...)` and `super(...)`

Constructors initialize an object. When a child object is created, Java must also initialize the state declared in its parent classes. The child and parent portions belong to **one object**, not separate parent and child objects.

### Constructor chaining with `this(...)`

A constructor can call another constructor in the same class using `this(...)`. This lets constructors share initialization logic instead of repeating field assignments.

For example, a class might offer different constructors depending on how much information is available: one accepts a name and age, while another also accepts a phone number or address. A shorter constructor can delegate to one that performs the common setup.

```java
class Student {
    String name;
    int age;

    Student(String name) {
        this(name, 0);
    }

    Student(String name, int age) {
        this.name = name;
        this.age = age;
    }
}
```

In Java, a `this(...)` constructor call must be the first statement in the constructor.

### Calling a superclass constructor with `super(...)`

A child constructor uses `super(...)` to choose and call a constructor in its **immediate superclass**. The superclass constructor runs before the child’s own initialization proceeds.

```java
class Vehicle {
    String a;
    String b;
    String c;

    Vehicle(String a, String b, String c) {
        this.a = a;
        this.b = b;
        this.c = c;
    }
}

class Car extends Vehicle {
    String d;
    String e;

    Car(String a, String b, String c, String d, String e) {
        super(a, b, c); // Initialize inherited Vehicle state
        this.d = d;
        this.e = e;
    }
}
```

The `super(...)` call must be the first statement in a Java constructor. It supplies the values the superclass needs to initialize its fields.

If a constructor does not explicitly call `this(...)` or `super(...)`, Java inserts a call to `super()`—the superclass’s no-argument constructor—if one is available.

Java supplies an implicit no-argument constructor for a class only when that class declares **no constructors**. If the superclass declares only constructors that require arguments, a child constructor must explicitly call a suitable one:

```java
class Vehicle {
    Vehicle(String name) {
        // Initialize Vehicle using name
    }
}

class Car extends Vehicle {
    Car(String name) {
        super(name); // Required: Vehicle has no no-argument constructor
    }
}
```

Fields have default values in Java, but those defaults do not replace running a constructor that performs required initialization.

**Key insight:** A child constructor must arrange for the parent constructor to run. If the parent requires arguments, the child must pass them explicitly.

**Key takeaway:** Use `this(...)` to delegate to another constructor in the same class and `super(...)` to select a constructor in the immediate superclass.

## The `this` and `super` keywords

**`this`** refers to the current object. It is often useful when a constructor parameter has the same name as an instance variable:

```java
class Student {
    String name;
    int age;

    Student(String name, int age) {
        this.name = name;
        this.age = age;
    }
}
```

Here, `this.name` and `this.age` refer to the current object’s fields. The unqualified names refer to the constructor parameters. Without `this`, an assignment such as `name = name` would refer to the parameter on both sides.

When the names do not conflict, `this` is optional:

```java
Student(String name1, int age1) {
    name = name1;
    age = age1;
}
```

**`super`** refers to the immediate superclass context. It can be used to call a superclass constructor or to refer to an accessible superclass field or method. There is no `super.super` syntax, and `super` does not make `private` members accessible.

A parent class does not automatically know which child class to create. A parent-typed variable can refer to a child object, but creating that object requires constructing the child class.

**Key takeaway:** `this` refers to the current object; `super` refers to accessible members and constructors of the immediate superclass.

## Overriding, overloading, and polymorphism

### Method overriding

A child **overrides** an inherited method when it defines a method with the same signature and supplies a different implementation.

If a child does not define its own version, it uses the inherited implementation. For example, if `Car` inherits `move()` from `Vehicle`, calling `move()` on a `Car` object runs the `Vehicle` version. If `Car` overrides `move()`, the `Car` version runs instead. A further subclass such as `ElectricCar` uses the implementation available from `Car` unless it overrides the method again.

A demonstration included a `Car` overriding `move()` to print the brand, its door count, and “vehicle started.” The door count appeared as `0`, Java’s default value for an `int` field that had not been assigned a different value.

The same pattern can apply to other subclasses, such as `Truck` or `Motorcycle`: common behavior can live in the parent, with child-specific behavior implemented where needed.

### The `@Override` annotation

A subclass can override a method without writing an annotation, but `@Override` asks the compiler to check that the method really does override a parent method:

```java
@Override
public void makeSound() {
    // Child-specific behavior
}
```

If the method is misspelled or renamed so it no longer matches a superclass method, the compiler reports an error. Without the annotation, the method might instead become a separate method, leaving the inherited implementation in place for calls to the original name.

**Key insight:** `@Override` is optional, but it helps catch mistakes in method names and signatures before the program runs.

### Overloading: compile-time polymorphism

**Method overloading** means defining several methods with the same name but different parameter lists. Java selects an applicable overload based on the arguments during compilation.

```java
int add(int a, int b)
int add(int a, int b, int c)
double add(double a, double b)
int add(String text, int number)
int add(int number, String text)
```

For instance, a call with three `int` arguments matches the three-parameter overload. The method name is the same, but the argument count and types distinguish the choices.

### Overriding: runtime polymorphism

**Runtime polymorphism** occurs when a call to an overridden method uses the implementation belonging to the object’s actual runtime type.

```java
class Animal {
    void makeSound() {
        System.out.println("Animal sound");
    }
}

class Dog extends Animal {
    @Override
    void makeSound() {
        System.out.println("Dog sound");
    }
}

Animal animal = new Dog();
animal.makeSound(); // Runs Dog's implementation
```

The reference type determines what the compiler permits you to call. The runtime object type determines which overridden implementation runs.

> The compiler checks the reference; the running program dispatches to the actual object’s override.

**Watch out:** If a method exists only on `Dog` and not on `Animal`, you cannot call it directly through an `Animal` reference. Casting can make such a call possible only when the object really is a `Dog` (or a subclass of `Dog`).

```java
((Dog) animal).someDogOnlyMethod();
```

Casting does not turn an `Animal` object into a `Dog`.

**Key takeaway:** Overloading is selected from the argument list at compile time; overriding lets the actual object’s type determine behavior at runtime.

## Upcasting and using parent-type references

A reference declared as a parent type can refer to an object created from a child class. This is often called **upcasting**:

```java
Animal a1 = new Dog();
```

This is valid because a `Dog` is an `Animal`. The reverse is not generally valid:

```java
Dog a2 = new Animal(); // Compile-time error
```

An `Animal` might be a dog, a cat, or another kind of animal, so the compiler cannot safely assume it is a `Dog`.

> A dog can be described as an animal, but an animal cannot automatically be identified as a dog.

This pattern makes it possible to handle different child types uniformly. For example, a program can keep dogs, cats, and cows in an `Animal` array and call a shared `makeSound()` method on each. Each object supplies its own overridden behavior. Adding another animal type can then fit into the same workflow.

The same idea can be useful for vehicles—such as electric, petrol, and diesel vehicles handled through a shared parent type—or for comparing sorting algorithms through a common contract and measuring their execution times.

These examples are not limited to collections. The important idea is that code can work through a shared parent type while individual objects provide their own overridden behavior.

**Key takeaway:** A parent-type reference lets you work with different child objects through a shared contract, while overridden methods preserve each object’s specific behavior.

## Shallow and deep copies

A **shallow copy** copies an object’s top-level field values. Primitive values are copied, but a reference field is copied as a reference: it still points to the same referenced object.

Suppose an object has an integer field `A` set to `5` and a field `B` referring to a `Car` object called `car1`. After a shallow copy, the new object has its own `A` value, but both objects’ `B` fields point to `car1`:

```text
Object 1: A = 5, B ─┐
                    ├──> car1
Object 2: A = 5, B ─┘
```

If `car1` changes—for example, its number of doors changes—both objects can observe the change because they share the same referenced car.

A **deep copy** creates a separate copy of the object and, when relevant, separate copies of the objects it refers to. If the copied car is independent, changing the original’s door count does not change the copy’s door count.

**Key insight:** Ask whether the copy has its own referenced object or still shares the original reference. Shared references can make changes visible through both objects.

**Key takeaway:** A shallow copy duplicates top-level values but can share referenced objects; a deep copy gives the copied structure independent objects.

## Imports when extending a class

A class can extend another class without an explicit `import` if both classes are in the same package. If the superclass is in a different package, the subclass must import it or use its fully qualified name.

```java
import some.package.Animal;

class Dog extends Animal {
    // Dog-specific members
}
```

An IDE may offer to add an import when it cannot resolve a class name. That suggestion comes from the IDE; it is not a Java compiler feature.

**Key takeaway:** Import a class when it is in a different package and you want to refer to it by its simple name.

## Quick reference

- **Inheritance:** `class Child extends Parent` — use when the child genuinely “is a” parent.
- **Java class inheritance:** Single, multilevel, and hierarchical inheritance are supported; a class cannot extend multiple classes.
- **Access:** `private` is limited to its declaring class; package-private is package-wide; `protected` adds subclass access; `public` is broadly accessible.
- **Constructor chaining:** `this(...)` calls another constructor in the same class; `super(...)` calls a constructor in the immediate superclass. Either call must be first in its constructor.
- **Default constructor:** Java supplies an implicit no-argument constructor only if no constructor is declared. An implicit `super()` requires an available superclass no-argument constructor.
- **`this`:** Refers to the current object, often to distinguish fields from same-named parameters.
- **`super`:** Refers to accessible superclass members or invokes a superclass constructor; it does not bypass `private` access.
- **Overloading:** Same method name, different parameter lists; selected at compile time.
- **Overriding:** Child supplies a method with the same signature; the runtime object determines which implementation runs. Use `@Override` to catch mistakes.
- **Parent references:** A parent reference can point to a child object; methods available to call are checked against the reference type.
- **Copying:** Shallow copies can share referenced objects; deep copies separate them.
- **Imports:** Needed to use a class by simple name when it is in a different package.

## Attachment: C22- oops.pdf (SESSION_DECK)
Saved: `c22-oops.pdf`

### Deck text

```
Week- 1

Backend Engineering
    Launchpad
      Aashray Agarwal
  Object Oriented
Programming in Java
Meet your Instructor
Aashray, a talented Software Engineer at Uber, brings
rich experience from his previous roles at Google and
Amazon. As a dedicated Backend Engineer, he holds a
strong interest in Distributed Systems, System Design,
Data   Structures,   Algorithms,   and   Competitive
Programming. Proﬁcient in Java, C, and C++, Aashray
combines technical excellence with a collaborative
and disciplined approach, making him a valuable               Aashray Agarwal
mentor for aspiring engineers.
                                                         Software engineer Uber
Agenda

  Classes And Objects   Inheritance
  Packages in Java      Abstraction
  OOPS pillars          Polymorphism
  Encapsulation         Live Coding
  QA
Introduction to Classes and Objects

  Class:

   ●   Blueprint for creating objects
   ●   Defines properties (fields) and
       behaviors (methods)

  Object:

   ●   Instance of a class
   ●   Holds state (fields) and
       behavior (methods)
Understanding Classes And
Objects
Constructors
A constructor is a special method used to initialize objects in Java. It is called when
an object of a class is created. Constructors are essential because they set the
initial state of an object by assigning values to its attributes. Unlike regular methods,
constructors do not have a return type, not even void.
Types of constructors:
 ●   Default constructor
 ●   No argument constructor
 ●   Parameterized constructor
 ●   All Argument constructor
 ●   Copy constructor
Class Deﬁnition
                   Class Name


                  Instance variables


                     Local variables

                      Constructor

                     Class body


                     Instance method
Object creation



                                     Object creation by
                                     invoking constructor




                  Invoking instance method on
                  myCar object
Variable Scope
Local Variables
  Definition: Variables declared within a method, constructor, or block.

  Scope: Accessible only within the method/block where they are declared.

  Lifetime: Exist only during the execution of the method/block. They are

  destroyed once the method exits.

  Default Value: No default value (must be initialized before use).
Instance Variables
  Definition: Variables declared inside a class but outside any method,

  constructor, or block.

  Scope: Each instance (object) of the class has its own copy. Accessible by all

  methods of the class.

  Lifetime: Exist as long as the object (instance) exists. When the object is

  destroyed (garbage collected), instance variables are destroyed.

  Default Value: Have default values (e.g., 0 for numbers, null for objects).
Class variables
  Definition: Declared with the keyword static inside a class but outside any

  method/block.

  Scope: Shared among all instances of the class (single copy per class).

  Lifetime: Exists for the entire lifetime of the class (till the program ends or

  class is unloaded).

  Default Value: Have default values similar to instance variables.
Packages in
java
  In Java, a package is a container for a collection of classes, sub-packages,
  and interfaces. Packages are used for the following purposes:


  Keeping name problems at bay. For example, in two packages,
  college.staff.cse.Employee and college.staff.ee.Employee, there could be two
  classes named Employee.
   ●   Making it easier to search for, locate, and use classes, interfaces,
       enumerations, and annotations
Packages in java

  Controlling access: package level access control is available in both protected
  and default modes. Classes in the same package and its subclasses can
  access a protected member. Only classes in the same package have access
  to a default member (which has no access specifier).

  Packages help in data encapsulation (or data-hiding).

  Subpackages - Subpackages are packages that are contained within another
  package. These are not automatically imported; they must be imported
  manually. Members of a subpackage also have no access privileges, therefore
  they are treated differently by protected and default access specifiers.
                    Packages in
                    java

Package Benefits:

Namespace Management: Avoids naming conflicts.

Access Protection: Controls access to classes and interfaces.

Code Organization: Organizes related classes and interfaces.
Packages in java
In Built Packages In Java
Object Oriented
Programming
  A programming paradigm based on the concept of "objects", which can
  contain data and methods.

  Emphasizes modularity, reusability, and flexibility.

  Objects are instances of classes, which define the properties and
  behaviors.

  Pillars of Object Oriented Programming

   ●   Encapsulation
   ●   Inheritance
   ●   Polymorphism
   ●   Abstraction
Object Oriented
Programming
Encapsulation
  Bundling of data (variables) and methods (functions) that operate on the
  data into a single unit called a class.

  Protects the internal state of an object from unintended modifications.

  Access to the data is restricted through public methods (getters and
  setters).

  Ensures data integrity and security.

  Increases code maintainability and flexibility.
Access Modiﬁers

  Access modifiers in Java determine the visibility and accessibility of
  classes, methods, and variables. They help implement encapsulation and
  control the exposure of class members to other parts of the program.
  Java provides four access modifiers: public, protected, default
  (package-private), and private.

  The public access modifier makes the class, method, or variable
  accessible from any other class.

  The protected access modifier makes the method or variable accessible
  within the same package and by subclasses in different packages.
Access Modiﬁers

  When no access modifier is specified, Java uses the default access level
  (package-private), making the method or variable accessible only within
  the same package.

  The private access modifier makes the method or variable accessible only
  within the class it is declared in.
Access
Modiﬁers
Access Modiﬁers
  Scope of Access Modifiers:

  Public: Accessible from any other class.

  Protected: Accessible within the same package and by subclasses
  in other packages.

  Default Package-private): Accessible only within the same
  package.

  Private: Accessible only within the class it is declared in.
Visibility of access Modiﬁers
              Visibility               Private        Default    Protected     Public


Same Class                       YES             YES            YES          YES

Same Package non-Subclass        NO              YES            YES          YES

Same Package Subclass            NO              YES            YES          YES

Different Package Non-Subclass   NO              NO             NO           YES

Different Package Subclass       NO              NO             YES          YES
Inheritance
  Mechanism where a new class (derived class) inherits properties and
  behaviors from an existing class (base class).

  Promotes code reuse and the creation of hierarchical relationships
  between classes.

  Allows the derived class to override or

  extend the functionalities of the base class.

  Supports polymorphic behavior.

  Reduces code redundancy and enhances code organization
Types Of Inheritance
Single Inheritance
Multilevel Inheritance
Hybrid Inheritance
Diamond Problem - Multiple Inheritance
  The diamond problem occurs in multiple inheritance when two classes
  inherit from a common superclass and a third class inherits from these two
  classes, leading to ambiguity. Java avoids this problem by not supporting
  multiple inheritance with classes.

  Java does not allow a class to inherit from more than one superclass. This
  restriction prevents the diamond problem, which can occur when there is
  ambiguity in the inheritance hierarchy. If multiple inheritance were
  allowed, a class could inherit the same method from multiple
  superclasses, causing confusion about which method to execute.

     A
    /\
    B C
    \/
     D
This and super keyword
  The this keyword in Java is a reference to the current object. It is used to
  eliminate confusion between class attributes and parameters with the
  same name, to call other constructors in the same class, and to pass the
  current object as a parameter to other methods.

  The super keyword in Java is a reference to the parent class object. It is
  used to call the superclass's methods and constructors, and to access the
  superclass variables.
This and super keyword
  Uses of this keyword

      Referencing Instance Variables
       ○ When parameter names are the same as instance variable
            names, this is used to differentiate between the instance
            variable and the parameter.
      Calling Another Constructor
       ○ this() can be used to call another constructor in the same class.
            This is known as constructor chaining within the same class.
      Passing Current Object as a Parameter
       ○ this can be used to pass the current object as a parameter to
            another method.
This and super keyword
  Uses of super keyword

      Calling Superclass Methods
       ○ super is used to call a method from the superclass that has
            been overridden in the subclass.
      Accessing Superclass Variables
       ○ super is used to access superclass variables when they are
            shadowed by subclass variables.
      Calling Superclass Constructor
       ○ super() is used to call the superclass's constructor. This is
            useful for initializing the superclass part of the subclass object.
It’s time for the QUIZ
Abstraction
  Hiding the complex implementation details and showing only the essential
  features of the object.

  Focuses on what an object does rather than how it does it.

  Abstract classes and interfaces

  are used to achieve abstraction.

  Simplifies complex systems by breaking

  them into smaller, manageable units.

  Enhances code readability and reduces complexity.
Abstraction using abstract class

  An abstract class is a class that cannot be instantiated on its own and is
  meant to be subclassed. It can have abstract methods (methods without a
  body) and concrete methods (methods with a body). Abstract classes are
  used to define a common interface for subclasses.

  Characteristics:

   ●   Can have both abstract and concrete methods.
   ●   Can have member variables.
   ●   Can have constructors.
   ●   Can implement methods from an interface.
   ●   Cannot be instantiated.
Abstraction using Interface

  An interface in Java is a reference type, similar to a class, that can contain only
  constants, method signatures, default methods, static methods, and nested types.
  Interfaces cannot contain instance fields or constructors. All methods in an
  interface are abstract by default (except default and static methods).

  Characteristics:

   ●   Can only have abstract methods (until Java 7.
   ●   From Java 8, can have default and static methods.
   ●   From Java 9, can have private methods.
   ●   Cannot have constructors.
   ●   Cannot have instance variables, only static and final variables.
   ●   A class can implement multiple interfaces.
Abstract class vs interface
Interface versus Concrete class
     Feature                   Interface                       Concrete Class




Instantiation    Cannot be instantiated                  Can be instantiated




Methods         Can have abstract, default, and static   Can have concrete methods,
                methods                                  static methods




Variables       Can only have static and final       
```
