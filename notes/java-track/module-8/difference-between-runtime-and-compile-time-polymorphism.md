# Difference between runtime and compile time polymorphism

- Track: Backend - Java Track  |  Module: Module 8
- Type: Video
- Duration: 22 min

## Video notes (AI summary from Airtribe)

The video explains the difference between **compile-time polymorphism** and **runtime polymorphism** in Java:

- **Compile-time polymorphism (method overloading):** Multiple methods share a name but have different parameter lists. The compiler selects an overload using the argument count and the arguments’ **declared types** at the call site. Runtime object types do not change that choice. A method cannot be overloaded by changing only its return type or parameter names; ambiguous calls, such as passing `null` to overloads for unrelated reference types, can produce compile-time errors.
- **Runtime polymorphism (method overriding):** A subclass or implementation provides a method with the same signature as one in its parent class or interface. When an overridable instance method is called through a parent or interface reference, the JVM dispatches to the implementation belonging to the object’s actual class. This supports extensible designs, such as different payment providers implementing a shared `Payment` interface.

The video emphasizes that when **overloading and overriding appear together**, Java first selects the method signature at compile time, then chooses the overriding implementation at runtime. Runtime dispatch does not switch to a different overload.

It also notes that static methods are hidden rather than dynamically overridden, fields are not polymorphic, and private or final methods cannot be overridden. Overall, use overloading for clear variations of one operation and overriding when different implementations should share a common abstraction.
