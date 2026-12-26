# OOPS - I

- Track: Backend - Java Track  |  Module: Module 4
- Speaker: Aashray
- Status: PAST

## Session notes (AI summary from Airtribe)

# Session Overview

These notes cover Java packages, fully qualified class names, imports, and how package names help avoid naming conflicts.  
They also explain access modifiers, encapsulation, and a report-card exercise involving private fields and input validation.  
A final reference answers a question about array creation and constructors.

## Packages are namespaces

A **package** groups Java types—such as classes—and provides a namespace for them. A class’s full identity is its package name followed by its class name, called its **fully qualified name**. For example, `school.math.Teacher` and `school.science.Teacher` are different types, even though both have the simple name `Teacher`.

Packages let separate parts of a program, or separate libraries, use common class names without requiring every class name to be globally unique.

> Think of a package as a namespace: it gives classes a longer, more specific name.

Packages can have names that look hierarchical, such as `school.math`, but each exact package name is distinct. Sharing a prefix does not mean one package is automatically part of another: `school.math` and `school.science` are separate packages.

An IDE may display packages in a folder-like structure, and source files are commonly arranged in matching directories. That is a useful visualization, but package identity comes from the package name—not from how many directory levels separate two files.

**Key insight:** For questions such as package-level access, the important test is whether two classes belong to the **same exact package**, not whether their package names share a prefix.

**Key takeaway:** A package provides a namespace; its folder-like display is a way to organize and visualize source files.

## Imports and fully qualified names

An **import** lets you refer to a class by its simple name instead of repeating its fully qualified name. It does not create a class; it makes the class’s name available for use in the source file.

```java
import school.Teacher;

class Demo {
    Teacher teacher = new Teacher();
}
```

If `Demo` and `Teacher` are in the same package, `Demo` can use `Teacher` by its simple name without an import.

If two packages each contain a class named `Teacher`, their fully qualified names distinguish them. You can import one and use its simple name while referring to the other by its fully qualified name:

```java
import school.math.Teacher;

class Demo {
    Teacher mathTeacher = new Teacher();
    school.science.Teacher scienceTeacher =
        new school.science.Teacher();
}
```

Java does not provide import aliases in this situation. If two classes with the same simple name would otherwise conflict, use fully qualified names to make the intended class explicit. A fully qualified reference does not need an import.

> When class names collide, the package-qualified name tells Java exactly which class you mean.

**Key takeaway:** Use imports for readability; use fully qualified names when you need to distinguish classes with the same simple name.

## Access modifiers and package access

For fields and methods, access modifiers determine where a member can be used:

- **`private`**: accessible only inside the class that declares it.
- **Package-private** (also called *default access*): accessible to classes in the same package, but not to classes in a different package.
- **`public`**: accessible from other classes wherever the declaring type itself is accessible.

If no access modifier is written for a field or method, it has package-private access. You do **not** write `default` as an access-modifier keyword.

| Where access occurs | `private` member | Package-private member | `public` member |
|---|---:|---:|---:|
| Inside the declaring class | Yes | Yes | Yes |
| In another class in the same package | No | Yes | Yes |
| In a different package | No | No | Yes |

This use of “default” means the modifier is omitted. It is distinct from a `default` method in an interface. **`protected`** was deferred for later coverage.

**Key takeaway:** An omitted access modifier on a field or method means package-private access.

## Encapsulation and controlled access

**Encapsulation** means bundling data and the methods that operate on it into a unit, such as a class. Access control supports encapsulation by controlling how other code can interact with that data.

Consider a bank account. Other code should not be able to directly replace its balance with any value it chooses. A class can keep the balance private and expose only the operations that callers are meant to use.

> Encapsulation is not just putting data and methods together; access control helps ensure data is used in permitted ways.

A **getter** returns a field’s value; a **setter** updates it. A private field remains inaccessible directly from other classes even when those classes have a reference to its object. They must use an accessible method if the class provides one.

| What callers should be able to do | What to expose |
|---|---|
| Neither read nor write the field | Keep it private; expose no getter or setter |
| Read, but not write | Provide a getter only |
| Write, but not read | Provide a setter only |
| Read and write | Provide both a getter and a setter |

A setter can validate a value before storing it. For important state, it can be better to expose meaningful operations—such as `deposit` and `withdraw`—rather than a general-purpose `setBalance` method. Those operations let the class control how its state changes.

**Watch out:** A setter is not automatically safe just because it is a method. It needs appropriate validation and logic. A field’s type alone does not enforce business rules: an `int` does not, for example, enforce that a value must be between 0 and 100.

**Key insight:** Keep fields private when you need control over what values can be stored; expose only the operations callers should be allowed to perform.

**Key takeaway:** Encapsulation protects state by making the class—not its callers—the authority on how that state is read or changed.

## Report-card exercise and input validation

The exercise was to design a `StudentReportCard` class with these private fields:

- Student name and roll number
- Math, science, and English scores

The constructor accepts the name and roll number. The class provides public getters for all fields and public setters for the three scores. Each setter accepts a score only if it is between 0 and 100; otherwise, it prints an error message and leaves the existing score unchanged.

A public `getPercentage` method returns the average of the three scores. The exercise also calls for a public grade method and a method to print the report card. The stated grade rule was **80% or higher → A**, with **F** as the fallback; the other grade thresholds and exact output format are not specified here.

Another class should use the report-card object’s constructor and methods rather than accessing its private fields directly. For example, it can set scores through the public setters and then call the report method.

**Watch out:** If a score is invalid, make sure the report card handles that state clearly. For an interactive program, you could prompt again until the user supplies a valid score.

When discussing edge cases in an interview, show what the current implementation does, identify what needs handling, and explain a possible approach. Implement the additional case if asked. Obvious, basic edge cases deserve attention; for more involved cases, explain what remains to be handled and clarify whether the interviewer wants it implemented.

**Key insight:** A class can enforce rules at the point where its data changes, so callers cannot bypass those rules by assigning fields directly.

**Key takeaway:** Use private fields and validated public methods to keep report-card data within its intended rules.

## Array creation and constructors

A class instance is created with `new ClassName(...)`, which invokes a constructor. Array creation is a special case: `new int[5]` creates an integer array of length five; it does not call a user-defined constructor.

```java
int[] scores = new int[5];
```

The brackets in `int[]` indicate an array type; the brackets in `new int[5]` specify the array’s length. Arrays can hold elements of a particular type, including primitive values or references to objects.

**Key takeaway:** `new int[5]` creates an array; it is not a call to a class constructor.

## Quick reference

- **Fully qualified name:** package name + class name, e.g. `school.math.Teacher`.
- **Import:** lets you use a type’s simple name; it does not create a class.
- **Same simple name in different packages:** use fully qualified names to distinguish the types.
- **Same package:** classes can use each other’s package-private members; they cannot directly access each other’s private members.
- **No access modifier on a field or method:** package-private access.
- **Private field:** expose a getter, setter, or meaningful operation only if callers should have that capability.
- **Validation:** check a value before storing it; reject invalid input without changing the existing value.
- **Array creation:** `new int[5]` creates an array; it does not invoke a user-defined constructor.

## Attachment: Week 2 Session 1 and Session 2 - BEL.pptx.pdf (SESSION_DECK)
Saved: `week-2-session-1-and-session-2-bel-pptx.pdf`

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
