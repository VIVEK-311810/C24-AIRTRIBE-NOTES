# Problem solving approach for low level design

- Track: Backend - Java Track  |  Module: Module 10
- Type: Video
- Duration: 24 min

## Video notes (AI summary from Airtribe)

The video presents a repeatable approach to low-level design (LLD): **don’t jump straight from a problem statement to classes or design patterns.** First clarify the problem, then define its scope, map user workflows, assign responsibilities, and only then draw diagrams.

Using a library system as an example, the instructor recommends clarifying unanswered questions about users, book copies, borrowing rules, fines, reservations, branches, integrations, and concurrency. Once these are resolved, define a concrete V1 scope—for example, one branch, member and librarian access, catalog search, checkout and returns, a five-book borrowing limit, and a 14-day loan period. Explicitly record what is out of scope.

Next, write the main use cases and their failure cases. For checkout, that includes checking member eligibility and copy availability, creating a loan, and handling errors such as an inactive member, borrowing-limit violations, or an unavailable copy. These workflows reveal the system’s concepts and responsibilities: members, book titles and copies, loans, a checkout service, repositories, and fine policies.

The design should give each component a clear responsibility. Entities protect their own rules and state; an application service coordinates a workflow across entities and repositories; policies calculate things such as fines; and notifications and payments remain separate concerns. The video emphasizes cohesive responsibilities, limited coupling, and avoiding classes that simply collect unrelated logic.

Use **class diagrams** to show structure and relationships, including meaningful multiplicities, and **sequence diagrams** to show how components collaborate in a workflow. Walking through those interactions also exposes transaction and concurrency requirements: for instance, saving a loan and marking a copy unavailable must be atomic, so simultaneous attempts to borrow the last copy cannot both succeed.

Finally, test the design against likely changes, such as premium-member borrowing limits or reservations, without forcing in patterns prematurely. The central takeaway is: **ask questions first, map the flow, assign responsibilities, then diagram the design.**
