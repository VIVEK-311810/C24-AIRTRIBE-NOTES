# Introduction to Low-Level Design

- Track: Backend - Java Track  |  Module: Module 10
- Type: Video
- Duration: 27 min

## Video notes (AI summary from Airtribe)

The video explains how **low-level design (LLD)** turns software requirements into implementable objects, contracts, and interactions. It distinguishes LLD from **high-level design (HLD)**: HLD outlines major services, infrastructure, data stores, and system-wide constraints, while LLD defines class responsibilities, APIs, state changes, algorithms, and how components work together.

Using a **parking lot system** as its main example, the lecture recommends first clarifying requirements and scope—such as vehicle types, floors, entry and exit points, pricing, and whether features like reservations are included. It then shows how to identify candidate entities (for example, parking lots, floors, spots, tickets, vehicles, and payments) and separate them from services and policies, such as spot allocation, fee calculation, payment processing, and persistence.

The design should make responsibilities and rules explicit. For instance, a parking spot should validate whether it can be occupied or released, and a ticket should follow defined states such as active, paid, and closed. Interfaces can isolate policies that may vary, such as allocation strategies, fee rules, or payment providers. The lecture connects this approach to object-oriented principles including encapsulation, dependency injection, the open–closed principle, and dependency inversion.

It also emphasizes documenting API inputs and outputs, expected failures, sequence of operations, and important invariants. Payment retries should be idempotent so a timeout does not cause a duplicate charge; concurrent entry points should not assign the same spot twice; and persistence failures should not leave system state inconsistent. Data structures and locking should be chosen to match the system’s scale rather than adding unnecessary complexity.

An elevator-system example reinforces the same workflow: clarify scope, identify entities and states, define scheduling policies, and map the interactions. The central takeaway is that effective LLD progresses from **requirements to responsibilities, from responsibilities to contracts, and from contracts to collaborating code**.
