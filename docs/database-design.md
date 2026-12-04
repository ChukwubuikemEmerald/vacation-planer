# Database Design

## Status, scope, and terminology

This document records the approved database design for Vacation Planner's single PostgreSQL database. It preserves the modular-monolith boundary: every table has one owning module, and other modules use the owner's public service interface rather than its ORM models or repositories. A foreign key is an integrity mechanism, not permission for direct cross-module data access.

The following are established product decisions:

- The MVP uses local email-and-password authentication, email verification, server-managed sessions, session revocation, and session expiration. External identity providers are outside MVP scope.
- Provider flight and accommodation offers are mutable and temporary. Expired records are deleted once no longer practically needed for a final price/availability comparison; no fixed retention period is imposed.
- Saved offers and selected trip offers have independent, immutable snapshots.
- Monetary amounts use exact PostgreSQL `NUMERIC` values with associated currencies; floating-point money is prohibited.
- Authenticated search history retains submitted searches and their returned result records close to permanently. Guests receive no persistent personal history.
- Travel-document bytes live in private external storage, not PostgreSQL. Documents are optional personal resources and may, but need not, be associated with a trip.

`Temporary` describes data that may be cleaned up as operational provider/search data expires. `Persistent` describes data retained for the life of the owning record, subject to approved account-deletion and legal-retention policies. `Snapshot` describes an immutable preserved record independent of mutable provider records.

## Entity catalog and ownership

| Owner | Entity | Primary key | Foreign keys and relationships | Important constraints | Lifecycle and deletion behaviour |
| --- | --- | --- | --- | --- | --- |
| Auth | `auth_identities` | `id` (UUID) | Referenced by one `users` row; parent of sessions and email-verification tokens. | MVP-only local identity: normalized email is unique; password hash is non-null; `email_verified_at` is nullable until verification. IDs are immutable. | Persistent. Direct deletion is restricted while a user exists; coordinated account deletion removes the user first. |
| Auth | `auth_sessions` | `id` (UUID) | `auth_identity_id` -> `auth_identities.id`; many sessions per identity; parent of refresh credentials. | Non-null issued/expiry timestamps; revocation timestamp/reason nullable; expiry after issue. IDs are immutable. | Persistent security data until expiry/revocation cleanup. `ON DELETE CASCADE` from identity. |
| Auth | `auth_session_refresh_credentials` | `id` (UUID) | `session_id` -> `auth_sessions.id`; many credentials form one rotating session lineage. | Store a one-way credential hash only; unique hash; issued/expiry timestamps; consumed/revoked timestamps; partial unique index on `session_id` where both timestamps are null enforces one current credential. | Temporary security data retained through the session's absolute expiry, including after revocation. `ON DELETE CASCADE` from session. |
| Auth | `auth_email_verification_tokens` | `id` (UUID) | `auth_identity_id` -> `auth_identities.id`; many historical tokens per identity. | Store a token hash only; non-null expiry; consumed timestamp nullable. At most one active token per identity by partial unique index. | Temporary security data. Expired/consumed tokens are cleaned up. `ON DELETE CASCADE` from identity. |
| Users | `users` | `id` (UUID) | `auth_identity_id` -> `auth_identities.id`; referenced by personal-data tables. | Unique `auth_identity_id`, enforcing one user profile per local identity. | Persistent. User deletion is coordinated; child personal data uses `RESTRICT`, not a broad cascade. |
| Flights | `flight_searches` | `id` (UUID) | Nullable `user_id` -> `users.id`; referenced by `history_entries`; parent of `flight_search_results`. | Stores normalized submitted query/parameters and submission time. `UNIQUE (id, user_id)` supports same-user History references. Authenticated searches linked to history are retained; guest-only searches have null user and may be temporary. | Persistent when history-linked; otherwise temporary. `RESTRICT` while referenced by history; result rows cascade when a search is deliberately removed. |
| Flights | `flight_offers` | `id` (UUID) | Referenced optionally by `flight_search_results`. | Non-null provider code and normalized offer identity (provider offer ID where reliable, otherwise fingerprint); expiry/status timestamps; exact money/currency fields. Unique provider identity where provider guarantees it. | Temporary provider data. Expired/obsolete rows may be deleted after final comparison needs end. Delete uses `SET NULL` on result links; never cascades to snapshots/history results. |
| Flights | `flight_search_results` | `id` (UUID) | `search_id` -> `flight_searches.id`; nullable `offer_id` -> `flight_offers.id`. | Unique `(search_id, result_position)`; non-negative result position; immutable captured result payload/version and provider identity. | Persistent for history-linked searches; otherwise temporary. `ON DELETE CASCADE` from search; `ON DELETE SET NULL` from current offer. |
| Accommodations | `accommodation_searches` | `id` (UUID) | Nullable `user_id` -> `users.id`; referenced by `history_entries`; parent of `accommodation_search_results`. | Stores normalized submitted query/parameters and submission time. `UNIQUE (id, user_id)` supports same-user History references. Authenticated searches linked to history are retained; guest-only searches have null user and may be temporary. | Persistent when history-linked; otherwise temporary. `RESTRICT` while referenced by history; result rows cascade when a search is deliberately removed. |
| Accommodations | `accommodation_offers` | `id` (UUID) | Referenced optionally by `accommodation_search_results`. | Provider identity/fingerprint and lifecycle fields as for flights. Nightly price and feeding cost are exact non-negative decimals with currency. No transport price. | Temporary provider data. `SET NULL` from result links on offer deletion; never cascades to snapshots/history results. |
| Accommodations | `accommodation_search_results` | `id` (UUID) | `search_id` -> `accommodation_searches.id`; nullable `offer_id` -> `accommodation_offers.id`. | Unique `(search_id, result_position)`; non-negative result position; immutable captured result payload/version and provider identity. | Persistent for history-linked searches; otherwise temporary. `ON DELETE CASCADE` from search; `ON DELETE SET NULL` from current offer. |
| Explore | `recommendation_categories` | `id` (UUID) | Parent of `attraction_categories`. | Unique stable code and name; only the approved limited category set is seeded. | Persistent reference data. Category deletion is restricted while in use. |
| Explore | `attractions` | `id` (UUID) | Parent of `attraction_categories`. | Minimum required fields: name, destination name, ISO country code, latitude, and longitude. Coordinates have range checks; category links are separate. | Persistent curated data. Deletion cascades only to its join rows. |
| Explore | `attraction_categories` | composite (`attraction_id`, `category_id`) | `attraction_id` -> `attractions.id`; `category_id` -> `recommendation_categories.id`. | Composite primary key prevents duplicate links. | Persistent join data. Cascades when its attraction is deleted; category deletion is restricted while linked. |
| Trips | `trips` | `id` (UUID) | `user_id` -> `users.id`; parent of trip snapshots; optionally referenced by travel documents. | `UNIQUE (id, user_id)` supports same-owner document association. Trip fields/lifecycle remain to be defined. | Persistent personal data. User deletion restricted; explicit trip deletion cascades strict child snapshots and sets document `trip_id` to null. |
| Trips | `trip_offer_snapshots` | `id` (UUID) | `trip_id` -> `trips.id`; many snapshots per trip. | Non-null offer kind, schema version, captured time, and JSONB payload. Immutable after insertion. | Snapshot. `ON DELETE CASCADE` from its trip; no FK to current provider offer. |
| Saved | `saved_offers` | `id` (UUID) | `user_id` -> `users.id`; parent of exactly one snapshot. | Each save action creates a new row. No unique constraint across user/offer identity: duplicates are allowed. | Persistent personal data. User deletion restricted; deliberate saved-offer deletion cascades its strict child snapshot. |
| Saved | `saved_offer_snapshots` | `id` (UUID) | `saved_offer_id` -> `saved_offers.id`; one-to-one. | Unique `saved_offer_id`; non-null offer kind, schema version, captured time, and JSONB payload. Immutable after insertion. | Snapshot. `ON DELETE CASCADE` from its saved offer; no FK to current provider offer. |
| Saved | `saved_searches` | `id` (UUID) | `user_id` -> `users.id`; many saved searches per user. | Versioned normalized search-definition payload; duplicate-search policy remains open. | Persistent personal data. User deletion restricted. |
| History | `history_entries` | `id` (UUID) | `user_id` -> `users.id`; composite (`flight_search_id`, `user_id`) -> `flight_searches(id, user_id)` or composite (`accommodation_search_id`, `user_id`) -> `accommodation_searches(id, user_id)`. | Current approved event types are `flight_search` and `accommodation_search`. A check constraint requires exactly the matching search FK for each type. | Persistent personal history. User/search deletion restricted until explicit history/account lifecycle processing. |
| Travel Documents | `travel_documents` | `id` (UUID) | `user_id` -> `users.id`; nullable composite (`trip_id`, `user_id`) -> `trips(id, user_id)`. | Unique opaque storage key; non-null metadata/storage reference; lifecycle status; file bytes and public URLs prohibited. | Persistent metadata for externally stored file. User deletion restricted; trip deletion sets `trip_id` to null; object cleanup is service-controlled. |

### Supporting search-result entities

`flight_search_results` and `accommodation_search_results` are supporting technical entities required to meet the approved history behavior. They are not a new user-facing feature. They connect a submitted search to the actual returned result records and retain an immutable captured result payload after a temporary provider-offer row is deleted. This avoids an unreliable URL, copied text description, or a fragile polymorphic foreign key.

## Authentication and sessions

Auth owns local email/password identity, verification, and sessions. `auth_identities` contains a normalized email, secure password hash, email-verification state, and identity lifecycle timestamps. The password must be hashed using a modern password-hashing algorithm selected during implementation; plaintext passwords are never stored or logged.

Verification tokens and refresh credentials are stored only as one-way hashes. A refresh credential is issued once in plaintext to the client, then only its hash is persisted in `auth_session_refresh_credentials`. A successful refresh rotates the credential in one database transaction: the submitted current credential is marked consumed, a replacement credential is inserted, and the replacement becomes the sole current credential for that session.

If a consumed, superseded, revoked, or expired credential is presented, Auth treats it as refresh-credential reuse: it rejects the request and revokes the entire session and all of its remaining refresh credentials. A revoked or expired session cannot be refreshed. Session and credential lineage are retained through the session's absolute expiry, including after revocation, then become eligible for cleanup; this keeps reuse detection available throughout the session's lifetime. Explicit logout revokes the session. Neither Flutter nor another backend module may make authentication, rotation, or session-validity decisions independently.

External identity provider fields are not part of the MVP schema. The stable internal UUID identity key keeps future extension possible without implementing external login now.

## Provider offers, searches, and history

### Provider identity and lifecycle

Flights and Accommodations own their own provider codes, provider offer identifiers, and generated fingerprints. An internal ID identifies the local row. A provider-supplied offer ID is used when it is documented as stable and unique within that provider; otherwise the module generates a normalized fingerprint from the stable offer attributes needed to distinguish it.

Current provider rows record status, `last_seen_at`, and expiry information. Once an offer expires, the relevant final price/availability comparison may be presented once. The module then deletes the obsolete provider row as soon as it is no longer practically needed for that comparison and any provider requirements permit it. There is deliberately no fixed retention duration.

### Search-history relationship

For a successful, user-submitted authenticated search, the application use-case coordinator first obtains and normalizes the provider response outside a database transaction. After Auth has resolved the acting user, it begins one PostgreSQL transaction and calls public module interfaces in order: Flights or Accommodations persists the submitted search, current-offer records as needed, and captured result records; History then creates the matching entry using the returned search reference. Both module services participate in the coordinator's transaction but retain ownership of their own tables and validation.

The transaction commits only after the search, all captured results, and its History entry have been created. If result persistence, history creation, authorization, or constraint validation fails, it rolls back all of those writes and no persistent history entry is exposed. Provider calls are not retried inside this transaction and cannot be rolled back; a failed request may be retried as a new search after the transaction has rolled back. Guest searches do not invoke History and may use the offer module's temporary-data lifecycle.

Every search-result row contains an immutable, versioned, **self-contained** result payload. It includes all fields required to display that flight or accommodation result after its linked current provider offer is gone: provider identity/reference, itinerary or property summary, captured availability/terms returned to the user, and exact captured price components with currencies. The optional `offer_id` is traceability only. When a temporary provider offer is deleted, `ON DELETE SET NULL` clears that link without changing the result payload; History therefore remains useful without retaining the expired offer row.

The `history_entries` relationship is intentionally explicit rather than polymorphic: it has one nullable flight-search reference and one nullable accommodation-search reference, constrained so exactly one matches the entry type. Each is a composite FK with `history_entries.user_id`, which verifies that the referenced authenticated search belongs to the same user. This strengthens the previously documented single-ID relationship without changing its ownership or lifecycle. It is preferable to a `(resource_type, resource_id)` pair, which PostgreSQL cannot protect with a normal foreign key.

The history-entry check has two permitted cases only: `flight_search` requires a non-null flight-search reference and null accommodation-search reference; `accommodation_search` requires the inverse. This check, together with the composite FKs, prevents an entry from pointing to both search types, neither search type, or another user's search.

**Open technical detail:** the exact query parameters and result fields captured for each provider type must be specified with the provider adapters before migrations are written. They must exclude credentials and unnecessary personal data.

## Monetary values

All prices use PostgreSQL `NUMERIC(18,2)` and a non-null three-character ISO 4217 `currency_code`. Floating-point types and PostgreSQL `money` are prohibited. Backend calculations use decimal arithmetic end-to-end.

`NUMERIC(18,2)` is the approved MVP representation because product pricing is expressed as normal decimal amounts such as ₦25,000.00. The precision/scale must be applied consistently to current offers, result payload validation, and saved/trip snapshots. No currency-conversion feature is introduced.

Before a monetary value reaches SQL, every API, provider-adapter, and internal command boundary must parse it as a decimal and reject—not round—any value with more than 18 total digits or more than two fractional digits. The validation examines the submitted decimal scale, including insignificant trailing digits; for example, `25.000` is rejected rather than silently normalized to `25.00`. Values are then written as exact decimals. `NUMERIC(18,2)` remains the database backstop for range and scale, while the backend validation prevents PostgreSQL's scale coercion from silently rounding an unvalidated input. Direct/manual writes must use the same validated ingestion path and are not an approved bypass.

At minimum, amount columns have non-negative checks and currency codes are validated against an application-maintained ISO 4217 allowlist. Accommodation offers and snapshots preserve separate nightly-price and feeding-cost amounts with their associated currency. Transport pricing is excluded from accommodation scope. A check constraint should require those components to use the same currency when both are present.

## Explore attractions and categories

The minimum practical location data for an `attractions` row is `name`, `destination_name`, `country_code` (ISO 3166-1 alpha-2), `latitude`, and `longitude`. `latitude` and `longitude` use exact decimal coordinates with range checks of `-90..90` and `-180..180` respectively. An index on `(country_code, destination_name)` supports destination browsing; an index on latitude/longitude supports the MVP's bounded nearby lookup over the curated attraction set. PostGIS and a separate destination entity are not required for this approved scope.

`recommendation_categories` is a one-level, controlled reference list with a stable machine-readable `code`, display `name`, and display order. `attraction_categories` remains the existing many-to-many relationship, so an attraction can be shown under more than one approved category without a hierarchy or polymorphic relation. The recommended initial category codes for confirmation are `popular_attractions`, `culture`, `nature`, `food_and_dining`, `shopping`, and `nightlife`.

**Confirmation required before Explore implementation:** the final category list and names. The listed codes are a proposed content taxonomy, not a newly established product feature. The limited-category requirement is established; no free-form user categories, category hierarchy, or new recommendation type is introduced.

## Saved and trip snapshots

Saved and trip snapshots are separate entities and never reference current provider-offer rows. They are immutable after insertion and use a hybrid structure:

- Queryable columns: owner FK, offer kind, schema version, provider code/reference where available, captured time, and optional provider expiry time.
- `payload JSONB`: versioned captured offer details, exact price amounts/currencies, and the information required to render the saved or selected offer independently.

The database requires a JSON object payload and non-null envelope values. Application validation enforces the schema-version-specific payload structure; PostgreSQL prevents ordinary updates to snapshot content. A new payload version requires a documented compatibility plan, not mutation of old snapshots.

Duplicates are intentionally allowed: every save action creates a new `saved_offers` row with its own ID, timestamp, and one immutable snapshot. Re-saving an offer neither overwrites nor deduplicates the earlier save.

## Travel-document storage and association

Travel Documents owns document metadata and lifecycle; object bytes are stored in a private external object store. A storage reference is an opaque key, not a public URL. The backend performs ownership checks and provides access only through backend-controlled or short-lived authorized storage operations.

A document is always owned by a user and can be created without a trip. It may optionally point to one trip owned by that same user. A trip has zero or more documents, and no trip requires a document. The composite foreign key prevents cross-user association at database level.

Recommended lifecycle metadata includes upload pending, available, quarantined, deletion requested, and deleted. The backend validates metadata, constrains approved upload types/sizes, scans uploaded files before availability, and records failures without exposing document contents. Deletion first revokes access and requests external-object deletion; the Travel Documents service then updates/removes metadata only after cleanup succeeds according to the approved retention policy.

**Open technical details:** storage provider, approved file types/sizes, malware-scanning integration, encryption/key-management policy, legal retention period, and failure-retry operations require security/operations confirmation.

## Foreign-key and lifecycle policy

All identity and entity primary keys are immutable. Foreign keys use `ON UPDATE RESTRICT` (or PostgreSQL's equivalent `NO ACTION`) rather than update cascades.

| Relationship | Delete action | Reason |
| --- | --- | --- |
| `auth_sessions` -> `auth_identities` | `CASCADE` | A session has no independent value. |
| `auth_session_refresh_credentials` -> `auth_sessions` | `CASCADE` | A refresh credential has no independent value outside its session. |
| `auth_email_verification_tokens` -> `auth_identities` | `CASCADE` | A verification token has no independent value. |
| `users` -> `auth_identities` | `RESTRICT` | Prevents accidental identity removal before coordinated account deletion. |
| `trips`, `saved_offers`, `saved_searches`, `history_entries`, `travel_documents` -> `users` | `RESTRICT` | Personal-data/account lifecycle requires explicit, authorized orchestration. |
| `trip_offer_snapshots` -> `trips` | `CASCADE` | Snapshot is a strict child of the deleted trip. |
| `saved_offer_snapshots` -> `saved_offers` | `CASCADE` | Snapshot is a strict child of the deleted saved record. |
| search results -> their search | `CASCADE` | A result row has no independent meaning without its search. |
| `history_entries` -> a search | `RESTRICT` | Prevents deleting durable history-linked search data accidentally. |
| search result -> current provider offer | `SET NULL` | Provider-offer cleanup must retain the result payload. |
| `travel_documents` -> `trips` | `SET NULL` | Deleting a trip must not delete an independent personal document. |
| `attraction_categories` -> `attractions` | `CASCADE` | The join row has no independent meaning. |
| `attraction_categories` -> `recommendation_categories` | `RESTRICT` | Prevents removal of a controlled category still in use. |

## Coordinated account deletion

Account deletion is a backend use case, not a cascade from `users`. Users owns authorization of the request and coordinates public lifecycle interfaces; it does not directly mutate another module's tables. The workflow is:

1. Users authorizes the request and prevents further account use through Auth's public interface.
2. Auth revokes every session and refresh credential for the identity and invalidates active verification tokens.
3. Travel Documents revokes document access, marks each document for deletion, deletes its external object, and retries failures. Its metadata is removed only after the external cleanup policy permits it.
4. Saved removes saved offers/snapshots and saved searches; Trips removes trips and their strict child snapshots; each owning module applies its documented deletion rules.
5. History applies the approved account-deletion retention policy to history entries and the referenced searches/result records. Flights and Accommodations remove only search/result data that History has released and then remove temporary offers under their normal lifecycle.
6. Once every restricted dependent record has been processed successfully, Users deletes the user profile and Auth deletes the identity; Auth's child session and verification records cascade.

The approved direction is near-permanent authenticated search history while the account remains active. **Retention policy still requiring approval:** whether an account-deletion request permanently deletes that history, anonymizes it, or retains it for a legally required period. Until that policy is approved, the workflow must not bypass the `RESTRICT` foreign keys or silently erase/retain history. External-object cleanup failure likewise keeps the coordinated deletion pending rather than leaving an accessible orphaned file.

## Indexes and implementation constraints

- Unique normalized email for local identities; partial unique active verification token per identity.
- Refresh-credential lookup index on credential hash, partial unique index for one current credential per session, and cleanup indexes on session/credential expiry and revocation state.
- Unique provider identity/fingerprint within each provider when source guarantees permit; indexes on offer status, expiry, and search dimensions.
- Unique `(search_id, result_position)` for each search-result table; indexes on search submission time and authenticated `user_id`.
- Index personal tables by `(user_id, created_at DESC)` or corresponding time field.
- Unique `saved_offer_snapshots.saved_offer_id`.
- `history_entries` check enforcing the correct single search FK for the entry type, plus `(user_id, occurred_at DESC)` index.
- Unique document storage reference and indexes on document owner and lifecycle status.
- Named check, unique, and FK constraints must be deterministic and describe their module/entity purpose.

## Remaining unresolved issues

The database model intentionally leaves the following for confirmation before migrations:

1. Provider API guarantees for offer IDs/fingerprints, permitted cleanup timing, and the exact final-comparison workflow.
2. Exact flight/accommodation query and result fields retained for history, including provider-specific payload schemas.
3. Saved-search duplicate policy and the detailed trip lifecycle fields.
4. Whether users may request account deletion, and the legally approved retention/deletion rules for history and other personal data.
5. Document storage provider, file policy, malware scanning, encryption/key management, retention, and cleanup retry operations.
6. The approved limited Explore category list and category-content governance.
