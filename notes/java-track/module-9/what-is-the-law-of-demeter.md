# What Is the Law of Demeter?

- Track: Backend - Java Track  |  Module: Module 9
- Type: Video
- Duration: 19 min

## Video notes (AI summary from Airtribe)

The video explains the **Law of Demeter**, also called the **principle of least knowledge**: an object should work with a small number of direct collaborators and avoid navigating through their internal objects—“talk to your immediate friends, not friends of friends.”

A chain such as `order.getCustomer().getAddress().getCity().getTaxRate()` couples the caller to several objects’ structures. If those structures change, the caller may need changes too. Deep navigation can also spread null checks, expose mutable data, complicate tests, and trigger inefficient database queries in ORM-backed code.

The suggested approach is to express what the caller needs through a focused, domain-oriented method or value object—for example, asking for a tax calculation or shipping zone rather than traversing an object graph. This keeps knowledge and behavior near the objects or services that own them, supports encapsulation, and makes callers less sensitive to internal changes.

The principle is a guideline, not a ban on dots or data access. Fluent APIs, immutable value transformations, DTO mapping, and projections may involve chaining without violating its intent. The key is to judge whether code exposes another object’s internals, not simply count method calls. The video also recommends keeping collection ownership and invariants protected, and refactoring chains around the caller’s real intent rather than adding forwarding methods that merely hide the same navigation.
