# Understanding LLD warehouse examples

- Track: Backend - Java Track  |  Module: Module 10
- Type: Video
- Duration: 29 min

## Video notes (AI summary from Airtribe)

The video walks through a low-level design for a simplified, single-warehouse management system, starting with business requirements and then developing its domain model, workflows, and safeguards.

- **Scope:** Track products by SKU and store them in bins, with each bin holding one SKU. The system supports receiving stock, reserving it for orders, picking, shipping, and inventory queries. Multi-warehouse transfers, expiry and serial-number tracking, route optimization, and carrier integration are out of scope.
- **Core inventory model:** A stock item tracks physical **on-hand** and **reserved** quantities; **available = on-hand − reserved**. The system must prevent negative quantities and reservations exceeding on-hand stock. Picking a reserved quantity reduces both on-hand and reserved.
- **Main domain objects:** Products, bins, stock items, orders and order lines, reservations, policies, repositories, and a warehouse service. Stock items protect quantity invariants; reservations explicitly link order demand to allocated stock. Policies decide where received goods are stored and how stock is allocated across bins. The service coordinates the workflow rather than owning every business rule.
- **Key workflows:** Receiving validates products, selects a compatible bin, updates stock, and records the receipt consistently. Reserving allocates available stock to an order, potentially across multiple bins, and should either complete fully or fail. Picking confirms that workers removed the reserved units; shipping is permitted only when all order lines are picked.
- **Reliability and concurrency:** Reservation updates must be atomic so concurrent orders cannot sell the same units. The video discusses version-based optimistic locking and conditional database updates. Idempotency keys prevent retried receiving or picking requests from changing stock twice. Short picks should be flagged as discrepancies rather than silently shipped.
- **Failure handling and testing:** Define clear failures for cases such as unknown products, insufficient stock, invalid quantities, missing bins, reservation conflicts, and short picks. Use domain-specific errors and monitor relevant metrics. Test inventory invariants, allocation policies, and service workflows with fake repositories; damaged goods are suggested as an extension, perhaps handled through blocked or quarantine stock.

The central design lesson is to model the warehouse’s physical reality, protect inventory invariants, make stock movements traceable, and use clear workflows and state transitions to expose failures and concurrency concerns.
