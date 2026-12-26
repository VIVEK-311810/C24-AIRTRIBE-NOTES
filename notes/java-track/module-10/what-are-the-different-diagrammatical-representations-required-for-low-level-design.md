# What are the different diagrammatical representations required for low level design

- Track: Backend - Java Track  |  Module: Module 10
- Type: Video
- Duration: 21 min

## Video notes (AI summary from Airtribe)

The video introduces UML as a modeling language for describing different aspects of a software system. It distinguishes **structural diagrams**, which show what exists and how parts relate, from **behavioral diagrams**, which describe what happens.

It explains the purpose of several commonly used diagrams:

- **Use-case diagrams** show the system boundary, external actors, and the goals they pursue. Actors can be people or other systems; use cases should describe actions, such as “check out copy.”
- **Class diagrams** show classes, their attributes and operations, and relationships. The video reviews visibility symbols (`+` public, `-` private, `#` protected, `~` package), along with relationships such as association, dependency, inheritance, and composition. Multiplicity indicates how many objects can participate in a relationship.
- **Sequence diagrams** show interactions over time: participants have lifelines, and messages are read from top to bottom. A library checkout example traces an actor’s request through a controller and service, including checks, loan creation, and persistence. It also highlights a possible concurrency issue if two requests both see a copy as available.
- **State diagrams** describe how an entity changes state in response to events. For example, a book copy can move between available, on-loan, lost, or damaged states.
- **Activity diagrams** show workflow, decisions, and branching—for example, the steps involved in returning a book and calculating any fine.

The examples emphasize keeping diagrams consistent with each other and using only the diagrams needed for the design. The video’s main takeaway is: **actors set scope, classes define structure, sequences show order, states define transition rules, and activities describe flow.**
