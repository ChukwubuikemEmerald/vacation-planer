# Vacation Planner

Vacation Planner is an Africa-first travel-planning application. It will let guests search travel information without registering, while authenticated users can use persistent personal features such as saved offers, saved searches, and personal history.

## Technology stack

| Area | Planned technology |
| --- | --- |
| Frontend | Flutter, Riverpod, Flutter Test |
| Backend | Python, FastAPI, Pydantic, Pytest |
| Persistence | PostgreSQL, SQLAlchemy 2.x, Alembic |

## Architecture summary

The application will be a modular monolith: one deployable backend and one PostgreSQL database, organized into modules with clear ownership boundaries. Each module owns its business logic and its tables. A module communicates with another module through an explicitly defined service interface; it must not manipulate another module's tables or depend on its internal implementation.

The backend is the source of truth for business rules. The Flutter frontend presents information and calls backend APIs; it does not replace backend validation or authorization.

## Planned modules

1. Auth
2. Users
3. Flights
4. Accommodations
5. Explore
6. Trips
7. Saved
8. History
9. Travel Documents

Detailed boundaries are in [docs/modules.md](docs/modules.md). The proposed relational model is in [docs/database-design.md](docs/database-design.md).

## Development status

Documentation initialization only. No application code, dependencies, schema migrations, or frontend implementation have been added.

Backend implementation must be completed before frontend implementation begins.
