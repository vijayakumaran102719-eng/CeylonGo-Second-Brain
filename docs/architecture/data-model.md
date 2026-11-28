# Data architecture

```mermaid
flowchart LR
  Profile["Provider profile"] --> Listing["Listing and verification"]
  Listing --> Capacity["Inventory and availability"]
  Listing --> Booking["Booking"]
  Traveler["Traveler"] --> Booking
  Booking --> Allocation["Allocation and history"]
  Capacity --> Allocation
  Booking --> Payment["Payment record"]
```

This conceptual workflow describes data responsibilities. Check actual foreign keys, ownership rules and constraints in the candidate ORM and DDL.

| Domain | Repository evidence at c6e4394 |
| --- | --- |
| Identity and listings | Users, provider profiles, listings, media and verification records |
| Booking consistency | Inventory units, availability slots, allocations, history and payments |
| Community and planning | Feed records, engagement, conversations and saved trips |
| Extension data | Traveler settings, recommendation activity, wallet records and Admin invitations across MVP upgrades |

The source has an MVP bootstrap, an upgrade sequence through `1.0.10` and a separate legacy numbered migration series. A script’s presence establishes source capability. The applied version requires evidence for the selected environment. See [database workflow](../development/migrations-and-seeding.md).
