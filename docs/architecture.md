# Architecture

## Established decisions

Vacation Planner uses a **modular monolith**. The backend is one application, with one PostgreSQL database, but it is divided into modules with explicit ownership boundaries. The required modules are Auth, Users, Flights, Accommodations, Explore, Trips, Saved, History, and Travel Documents.

The backend is the source of truth for business logic. The Flutter frontend primarily renders data and invokes backend APIs.

## Module ownership

Every module owns:

- Its business rules and internal services.
- Its tables and schema migrations.
- Validation and authorization for changes to its data.
- The public service interface it exposes to other modules.

Having all tables in one database does not make them shared implementation details. Table ownership is a logical boundary that must be respected in code and reviews.

## Communication rules

1. A module must access another module's capabilities only through that module's explicit service interface.
2. A module must not query, insert, update, or delete another module's tables directly.
3. A module must not import another module's private models, repositories, or implementation services.
4. A public interface should expose the smallest stable contract needed: identifiers, read models, commands, and domain-specific outcomes—not database sessions or ORM entities.
5. Cross-module work must keep authorization in the owning module. A caller may request an operation; the owner decides whether it is allowed.
6. Database foreign keys may preserve referential integrity, but they do not authorize cross-module table access or transfer table ownership.

**Technical proposal:** use application-level service interfaces within the monolith initially. No event bus, message broker, or microservice boundary is implied by this documentation.

## Backend and frontend responsibilities

| Backend | Frontend |
| --- | --- |
| API contracts, authentication, authorization, validation, business rules, provider-data handling, persistence, and audit/history behavior | Flutter presentation, navigation, local interaction state, API invocation, and user-facing validation feedback |
| Enforces guest versus authenticated access and persistent-feature eligibility | May allow a guest flow, but cannot grant persistent access or treat local state as authoritative |
| Creates and preserves required snapshots | Displays server-provided snapshots and current offer data |

The frontend must not be the sole place where pricing, offer eligibility, permissions, expiration handling, or document access is decided.

## Cross-module business logic

The following interactions are established by the product context:

- Auth establishes local email/password identity, email verification, and server-managed revocable sessions; Users owns the user profile associated with that identity. External identity providers are outside the MVP scope.
- Flights and Accommodations own provider-supplied offers, which may change or expire and be deleted when no longer practically needed. They also own the submitted-search and result records used by History.
- Saved may persist a user-owned snapshot of an offer so that the saved information remains available even if the provider data changes.
- Trips must preserve selected offer information independently of later provider changes.
- History records authenticated users' successful submitted flight and accommodation searches, with explicit references to the owning search and its result records. Guests do not receive persistent history.
- Travel Documents owns document metadata and storage references. File contents live outside PostgreSQL; documents are optional resources that can remain independent of a trip.

**Technical proposal:** coordinate a cross-module use case through an application service that calls participating public interfaces in a clear order. For example, a save-offer use case obtains a read snapshot from Flights or Accommodations, then asks Saved to persist it. The coordinator must not bypass either module's ownership boundary.

For authenticated search history, the coordinator asks Flights or Accommodations to create the submitted search and its captured result records, then asks History to create an entry referencing that specific search. History must not query offer tables directly or use an unprotected polymorphic `(type, id)` reference.

The authenticated-search coordinator uses one PostgreSQL transaction for the offer-module search/result writes and the History entry. It commits all of those records together or rolls them all back; provider network calls happen before that transaction and remain outside its rollback boundary.

## Boundary review checklist

Before adding a dependency, verify that the consumer needs a public capability rather than a table, ORM model, or repository; that the owner exposes a minimal contract; and that failure, authorization, and transaction behavior are specified. New cross-module business rules should be recorded in the module documentation and tested at the interface boundary.
