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
| Auth | `auth_sessions` | `id` (UUID) | `auth_identity_id` -> `auth_identities.id`; many sessions per identity. | Store a hash of the refresh/session secret, never its plaintext. Non-null issued/expiry timestamps; revocation timestamp nullable; expiry after issue. | Persistent security data until expiry/revocation cleanup. `ON DELETE CASCADE` from identity. |
| Auth | `auth_email_verification_tokens` | `id` (UUID) | `auth_identity_id` -> `auth_identities.id`; many historical tokens per identity. | Store a token hash only; non-null expiry; consumed timestamp nullable. At most one active token per identity by partial unique index. | Temporary security data. Expired/consumed tokens are cleaned up. `ON DELETE CASCADE` from identity. |
| Users | `users` | `id` (UUID) | `auth_identity_id` -> `auth_identities.id`; referenced by personal-data tables. | Unique `auth_identity_id`, enforcing one user profile per local identity. | Persistent. User deletion is coordinated; child personal data uses `RESTRICT`, not a broad cascade. |
| Flights | `flight_searches` | `id` (UUID) | Referenced by `history_entries`; parent of `flight_search_results`. | Stores normalized submitted query/parameters and submission time. Authenticated searches linked to history are retained; guest-only searches may be temporary. | Persistent when history-linked; otherwise temporary. `RESTRICT` while referenced by history; result rows cascade when a search is deliberately removed. |
| Flights | `flight_offers` | `id` (UUID) | Referenced optionally by `flight_search_results`. | Non-null provider code and normalized offer identity (provider offer ID where reliable, otherwise fingerprint); expiry/status timestamps; exact money/currency fields. Unique provider identity where provider guarantees it. | Temporary provider data. Expired/obsolete rows may be deleted after final comparison needs end. Delete uses `SET NULL` on result links; never cascades to snapshots/history results. |
| Flights | `flight_search_results` | `id` (UUID) | `search_id` -> `flight_searches.id`; nullable `offer_id` -> `flight_offers.id`. | Unique `(search_id, result_position)`; non-negative result position; immutable captured result payload/version and provider identity. | Persistent for history-linked searches; otherwise temporary. `ON DELETE CASCADE` from search; `ON DELETE SET NULL` from current offer. |
| Accommodations | `accommodation_searches` | `id` (UUID) | Referenced by `history_entries`; parent of `accommodation_search_results`. | Stores normalized submitted query/parameters and submission time. Authenticated searches linked to history are retained; guest-only searches may be temporary. | Persistent when history-linked; otherwise temporary. `RESTRICT` while referenced by history; result rows cascade when a search is deliberately removed. |
| Accommodations | `accommodation_offers` | `id` (UUID) | Referenced optionally by `accommodation_search_results`. | Provider identity/fingerprint and lifecycle fields as for flights. Nightly price and feeding cost are exact non-negative decimals with currency. No transport price. | Temporary provider data. `SET NULL` from result links on offer deletion; never cascades to snapshots/history results. |
| Accommodations | `accommodation_search_results` | `id` (UUID) | `search_id` -> `accommodation_searches.id`; nullable `offer_id` -> `accommodation_offers.id`. | Unique `(search_id, result_position)`; non-negative result position; immutable captured result payload/version and provider identity. | Persistent for history-linked searches; otherwise temporary. `ON DELETE CASCADE` from search; `ON DELETE SET NULL` from current offer. |
| Explore | `recommendation_categories` | `id` (UUID) | Parent of `attraction_categories`. | Unique stable code and name; only the approved limited category set is seeded. | Persistent reference data. Category deletion is restricted while in use. |
| Explore | `attractions` | `id` (UUID) | Parent of `attraction_categories`. | Required descriptive/location fields remain to be defined. | Persistent curated data. Deletion cascades only to its join rows. |
| Explore | `attraction_categories` | composite (`attraction_id`, `category_id`) | `attraction_id` -> `attractions.id`; `category_id` -> `recommendation_categories.id`. | Composite primary key prevents duplicate links. | Persistent join data. Cascades when its attraction is deleted; category deletion is restricted while linked. |
| Trips | `trips` | `id` (UUID) | `user_id` -> `users.id`; parent of trip snapshots; optionally referenced by travel documents. | `UNIQUE (id, user_id)` supports same-owner document association. Trip fields/lifecycle remain to be defined. | Persistent personal data. User deletion restricted; explicit trip deletion cascades strict child snapshots and sets document `trip_id` to null. |
| Trips | `trip_offer_snapshots` | `id` (UUID) | `trip_id` -> `trips.id`; many snapshots per trip. | Non-null offer kind, schema version, captured time, and JSONB payload. Immutable after insertion. | Snapshot. `ON DELETE CASCADE` from its trip; no FK to current provider offer. |
| Saved | `saved_offers` | `id` (UUID) | `user_id` -> `users.id`; parent of exactly one snapshot. | Each save action creates a new row. No unique constraint across user/offer identity: duplicates are allowed. | Persistent personal data. User deletion restricted; deliberate saved-offer deletion cascades its strict child snapshot. |
| Saved | `saved_offer_snapshots` | `id` (UUID) | `saved_offer_id` -> `saved_offers.id`; one-to-one. | Unique `saved_offer_id`; non-null offer kind, schema version, captured time, and JSONB payload. Immutable after insertion. | Snapshot. `ON DELETE CASCADE` from its saved offer; no FK to current provider offer. |
| Saved | `saved_searches` | `id` (UUID) | `user_id` -> `users.id`; many saved searches per user. | Versioned normalized search-definition payload; duplicate-search policy remains open. | Persistent personal data. User deletion restricted. |
| History | `history_entries` | `id` (UUID) | `user_id` -> `users.id`; nullable `flight_search_id` -> `flight_searches.id`; nullable `accommodation_search_id` -> `accommodation_searches.id`. | Current approved event types are `flight_search` and `accommodation_search`. A check constraint requires exactly the matching search FK for each type. | Persistent personal history. User/search deletion restricted until explicit history/account lifecycle processing. |
| Travel Documents | `travel_documents` | `id` (UUID) | `user_id` -> `users.id`; nullable composite (`trip_id`, `user_id`) -> `trips(id, user_id)`. | Unique opaque storage key; non-null metadata/storage reference; lifecycle status; file bytes and public URLs prohibited. | Persistent metadata for externally stored file. User deletion restricted; trip deletion sets `trip_id` to null; object cleanup is service-controlled. |

### Supporting search-result entities

`flight_search_results` and `accommodation_search_results` are supporting technical entities required to meet the approved history behavior. They are not a new user-facing feature. They connect a submitted search to the actual returned result records and retain an immutable captured result payload after a temporary provider-offer row is deleted. This avoids an unreliable URL, copied text description, or a fragile polymorphic foreign key.

## Authentication and sessions

Auth owns local email/password identity, verification, and sessions. `auth_identities` contains a normalized email, secure password hash, email-verification state, and identity lifecycle timestamps. The password must be hashed using a modern password-hashing algorithm selected during implementation; plaintext passwords are never stored or logged.

Verification tokens and session/refresh credentials are stored only as one-way hashes. The backend issues and validates sessions, enforces expiry, and records revocation. Neither Flutter nor another backend module may make authentication or session-validity decisions independently.

External identity provider fields are not part of the MVP schema. The stable internal UUID identity key keeps future extension possible without implementing external login now.

## Provider offers, searches, and history

### Provider identity and lifecycle

Flights and Accommodations own their own provider codes, provider offer identifiers, and generated fingerprints. An internal ID identifies the local row. A provider-supplied offer ID is used when it is documented as stable and unique within that provider; otherwise the module generates a normalized fingerprint from the stable offer attributes needed to distinguish it.

Current provider rows record status, `last_seen_at`, and expiry information. Once an offer expires, the relevant final price/availability comparison may be presented once. The module then deletes the obsolete provider row as soon as it is no longer practically needed for that comparison and any provider requirements permit it. There is deliberately no fixed retention duration.

### Search-history relationship

For a successful, user-submitted authenticated search, the owning offer module records the normalized search and its result rows, then History creates an entry that references exactly that search. History does not persist keystrokes, interim filter changes, background refreshes, failed requests, raw provider responses, or URL-only pointers. Guests may search but do not get a persistent History entry.

The search-result row contains an immutable, versioned result payload captured when the result was returned. Its optional link to the current provider-offer row is cleared when that temporary offer is deleted. Therefore history remains useful and relationally connected to its actual search and result records without retaining expired provider-offer rows indefinitely.

The `history_entries` relationship is intentionally explicit rather than polymorphic: it has one nullable FK for flights and one for accommodations, constrained so exactly one matches the entry type. This is preferable to a `(resource_type, resource_id)` pair, which PostgreSQL cannot protect with a normal foreign key.

**Open technical detail:** the exact query parameters and result fields captured for each provider type must be specified with the provider adapters before migrations are written. They must exclude credentials and unnecessary personal data.

## Monetary values

All prices use PostgreSQL `NUMERIC(18,2)` and a non-null three-character ISO 4217 `currency_code`. Floating-point types and PostgreSQL `money` are prohibited. Backend calculations use decimal arithmetic end-to-end.

`NUMERIC(18,2)` is the approved MVP representation because product pricing is expressed as normal decimal amounts such as ₦25,000.00. The precision/scale must be applied consistently to current offers, result payload validation, and saved/trip snapshots. No currency-conversion feature is introduced.

At minimum, amount columns have non-negative checks and currency codes are validated against an application-maintained ISO 4217 allowlist. Accommodation offers and snapshots preserve separate nightly-price and feeding-cost amounts with their associated currency. Transport pricing is excluded from accommodation scope. A check constraint should require those components to use the same currency when both are present.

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

Coordinated account deletion is a backend use case, not a cascade from `users`: it must authorize the request, invoke each owning module's lifecycle operation, revoke sessions, handle external document cleanup, process history according to the approved retention policy, then remove the profile and identity in a safe order.

## Indexes and implementation constraints

- Unique normalized email for local identities; partial unique active verification token per identity.
- Session lookup index on credential hash and cleanup index on expiry/revocation state.
- Unique provider identity/fingerprint within each provider when source guarantees permit; indexes on offer status, expiry, and search dimensions.
- Unique `(search_id, result_position)` for each search-result table; indexes on search submission time.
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
6. The approved limited Explore category list, attraction location fields, and category-content governance.
