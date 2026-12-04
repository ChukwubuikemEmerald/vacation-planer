# Development Guidelines

These guidelines govern the planned implementation. They should be reviewed alongside the architecture and database-design documents before code is added.

## Naming conventions

- Python: `snake_case` for functions, variables, modules, and package names; `PascalCase` for classes; `UPPER_SNAKE_CASE` for constants.
- FastAPI: name endpoints around resources and actions consistently; use clear request/response Pydantic models rather than exposing ORM models directly.
- SQLAlchemy/PostgreSQL: use `snake_case` plural table names; primary keys use `id`; foreign keys use `<referenced_entity>_id`; indexes and constraints should have deterministic descriptive names.
- Alembic: use a concise revision message that states the schema change; do not edit migrations that have already been shared or applied outside local development.
- Flutter/Dart: use standard Dart conventions—`lower_snake_case` files, `lowerCamelCase` members, and `UpperCamelCase` types. Riverpod provider names should describe their state or capability.
- Modules: use the established module names consistently. Do not introduce a new module or reassign table ownership without an architecture decision.

## Coding standards

- Keep business rules in the backend. The frontend may improve usability but must not be the only enforcement point for authorization, validation, prices, offer expiry, or persistence rules.
- Keep modules cohesive. Use explicit service interfaces for cross-module collaboration; never query or mutate another module's tables directly.
- Keep API, service, persistence, and provider-integration concerns distinct. Exact package layout is an implementation detail to decide before coding.
- Type public Python interfaces and use Pydantic models at API boundaries. Validate all external input, including provider payloads.
- Treat provider flight and accommodation data as mutable and potentially expired. Do not use current provider data as a substitute for a required saved/trip snapshot.
- Use PostgreSQL `NUMERIC(18,2)` and decimal arithmetic for monetary values. Never use floating-point types or PostgreSQL `money`; always persist and validate the associated ISO currency code.
- Reject monetary inputs with more than 18 total digits or more than two submitted fractional digits before persistence; never silently quantize or round them to fit the database scale.
- Treat current provider offers as temporary. Their deletion must not remove retained authenticated search-result records or saved/trip snapshots.
- Keep snapshots immutable and versioned. Do not overwrite an existing saved-offer snapshot when the same offer is saved again; duplicates are permitted as separate saved records.
- Record authenticated history only for successful submitted flight/accommodation searches. Preserve relational links to the search and captured result records; do not use a polymorphic foreign-key pattern or persist guest history.
- Keep travel-document bytes out of PostgreSQL. Avoid logging document contents, credentials, tokens, or sensitive personal data.

## Testing expectations

- Backend: use Pytest for unit tests of module rules, API tests for request/response and authorization behavior, and integration tests for persistence and module-interface interactions.
- Frontend: use Flutter Test for widgets, Riverpod state behavior, and API-client presentation behavior once frontend work is authorized.
- Test guest search access and authenticated-only persistent features explicitly.
- Test provider-offer changes and expiry against saved-offer and trip snapshot preservation.
- Test exact decimal monetary values and currency preservation, including nightly price and feeding cost, and verify no transport price is added to accommodation scope.
- Test duplicate saves: each save creates a distinct saved record and immutable snapshot.
- Test durable authenticated search history after linked current provider-offer rows are deleted; guests must not receive persistent history.
- Test that authenticated search, captured result records, and History entry commit together and roll back together on failure; test self-contained historical payload rendering after offer deletion.
- Test refresh-credential rotation, session revocation/expiry, and reuse detection, including revocation of the affected session after a superseded credential is presented.
- Test travel-document authorization, same-owner optional trip association, and metadata/storage-reference handling without placing file bytes in the relational database.
- Add regression coverage for each fixed defect and for cross-module behavior that relies on a public interface.

Use disposable PostgreSQL databases or schemas with migrations applied for integration tests, transaction rollback where suitable for fixture isolation, and provider mocks at the adapter boundary. The formal coverage threshold, if any, remains for team confirmation; behavior-based coverage is required regardless.

## Migration rules

- Use Alembic for every PostgreSQL schema change; do not alter deployed schemas manually.
- Each migration must identify its owning module in its message or accompanying documentation.
- Write reversible migrations where safely possible and document any irreversible data transformation.
- Review lock risk, backfill size, nullability transitions, defaults, indexes, and rollback behavior before applying a migration.
- Split unsafe production changes into compatible stages (for example: add nullable field, backfill, deploy code, then enforce constraint).
- Preserve table ownership. A migration must not use direct schema changes as a workaround for a missing cross-module interface.
- Maintain one linear Alembic migration history for the single database. Each revision must identify its owning module and be verified against PostgreSQL, including fresh upgrade and relevant data-upgrade paths.

## Git practices

- Use focused commits with imperative, descriptive messages.
- Keep unrelated formatting, refactors, and feature work separate.
- Include tests and documentation updates with the behavior or schema change they cover.
- Request review for changes that alter public interfaces, module ownership, migrations, authentication/authorization, snapshot behavior, or document storage handling.
- Do not commit secrets, tokens, private keys, production data, or uploaded travel documents.

## Security expectations

- Authenticate and authorize every persistent personal-data operation server-side.
- Apply least privilege to database users, object storage, provider credentials, and operational access.
- Store secrets outside source control and rotate/revoke them through the chosen deployment process. Store only password, verification-token, and session-token hashes in the database; never log their plaintext values.
- Validate and constrain uploads before storing travel documents; use non-guessable storage references and access-controlled retrieval.
- Keep document storage private, perform ownership checks server-side, and scan uploads before they become available. Deletion must revoke access and coordinate external-object cleanup rather than relying on a database cascade.
- Use parameterized ORM/query mechanisms; never compose SQL from untrusted input.
- Log enough security-relevant events for investigation while minimizing personal data and never logging credentials, tokens, or document contents.
- Define data-retention, account deletion, document deletion, encryption, and audit requirements before implementing the affected features. These details are not yet established in the project context.
