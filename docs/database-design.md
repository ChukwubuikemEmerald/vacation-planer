# Proposed Database Design

## Status and scope

This is a technical proposal for the single PostgreSQL database. It turns established product requirements into candidate entities and constraints; it does not establish unapproved product features. Items marked **Requires confirmation** are deliberately unresolved. All listed tables have one logical owning module even though they reside in one database.

## Proposed entities and ownership

| Owner | Proposed table/entity | Purpose |
| --- | --- | --- |
| Auth | `auth_identities` | Authentication identity and provider linkage. Exact credential/session model requires confirmation. |
| Auth | `auth_sessions` | Session or refresh-token records, if server-side sessions are used. Requires confirmation. |
| Users | `users` | User profile, keyed to one authentication identity. Profile fields require confirmation. |
| Flights | `flight_searches` | Optional persisted search context. Persistence policy requires confirmation. |
| Flights | `flight_offers` | Current normalized provider flight offers; provider data may change or expire. Retention policy requires confirmation. |
| Accommodations | `accommodation_searches` | Optional persisted search context. Persistence policy requires confirmation. |
| Accommodations | `accommodation_offers` | Current normalized provider accommodation offers, including nightly price and feeding cost. Transport price is excluded. |
| Explore | `recommendation_categories` | Limited controlled set of recommendation categories. Seed/content governance requires confirmation. |
| Explore | `attractions` | Popular attractions and nearby-recommendation source data. Geographic model requires confirmation. |
| Explore | `attraction_categories` | Join between attractions and controlled categories, if an attraction can have multiple categories. Requires confirmation. |
| Trips | `trips` | A user-owned trip. Fields and lifecycle require confirmation. |
| Trips | `trip_offer_snapshots` | Immutable selected-offer information retained independently of provider changes. |
| Saved | `saved_offers` | A user-owned saved offer and its saved timestamp/type. |
| Saved | `saved_offer_snapshots` | Preserved information available at the time an offer was saved. |
| Saved | `saved_searches` | Authenticated user's saved search definition. Search payload format requires confirmation. |
| History | `history_entries` | Authenticated user's personal history. Event vocabulary and retention require confirmation. |
| Travel Documents | `travel_documents` | Document metadata and external object-storage reference; never the file bytes. |

## Proposed relationships and foreign keys

The following referential relationships are proposed. A foreign key is a database-integrity mechanism only; consuming code must still use the owning module's public interface.

| Child table | Proposed foreign key | Relationship | Notes |
| --- | --- | --- |
| `users` | `auth_identity_id` -> `auth_identities.id` | One user profile per authentication identity | **Requires confirmation:** whether users and identities are strictly 1:1 and which module provisions the profile. |
| `auth_sessions` | `auth_identity_id` -> `auth_identities.id` | Many sessions per identity | **Requires confirmation:** only if server-side sessions are adopted. |
| `attraction_categories` | `attraction_id` -> `attractions.id` | Many category links per attraction | **Assumption:** attractions may belong to more than one permitted category. |
| `attraction_categories` | `category_id` -> `recommendation_categories.id` | Many attraction links per category | Same assumption. |
| `trips` | `user_id` -> `users.id` | Many trips per user | Established need for personal trip ownership; exact trip lifecycle is open. |
| `trip_offer_snapshots` | `trip_id` -> `trips.id` | Many selected snapshots per trip | Snapshot payload must be self-contained for preservation. |
| `saved_offers` | `user_id` -> `users.id` | Many saved offers per user | Persistent saved offers require authentication. |
| `saved_offer_snapshots` | `saved_offer_id` -> `saved_offers.id` | One preserved snapshot per saved offer | **Assumption:** one snapshot is retained for each saved-offer record. |
| `saved_searches` | `user_id` -> `users.id` | Many saved searches per user | Persistent saved searches require authentication. |
| `history_entries` | `user_id` -> `users.id` | Many history records per user | Exact activities recorded require confirmation. |
| `travel_documents` | `user_id` -> `users.id` | Many documents per user | Document ownership/access delegation requires confirmation. |
| `travel_documents` | `trip_id` -> `trips.id`, nullable | Optional document-to-trip association | **Requires confirmation:** whether documents are associated with trips. |

Flight and accommodation offer tables intentionally have no proposed foreign key from snapshots to current offers. This supports the established requirement that saved and trip offer details remain independent of provider changes or expiry. A snapshot may carry provider/offer reference values for traceability, but those values must not be required to resolve the preserved display or pricing information.

## Snapshot model

**Established:** saved offers preserve information available when saved, and selected trip offers preserve information independently of subsequent provider changes.

**Technical proposal:** model each snapshot as an append-only record with:

- Snapshot owner (`saved_offer_id` or `trip_id`).
- Offer kind (`flight` or `accommodation`).
- Provider identifier and provider offer reference, if supplied.
- Captured-at timestamp and an optional provider expiry timestamp.
- A versioned structured snapshot payload containing the information needed to render the selection, including the applicable price components.

**Requires confirmation:** whether snapshots need individual normalized columns in addition to a versioned structured payload; currency representation; and whether a single trip can include multiple selections of the same offer.

For accommodations, the captured pricing information must represent nightly price and feeding cost. Transport pricing must not be introduced into accommodation data or snapshots.

## Constraints and indexes

| Area | Proposed constraint or index | Status |
| --- | --- | --- |
| Identity | Unique `auth_identities(provider, provider_subject)` or equivalent provider-identity key | Requires confirmation of auth providers. |
| Users | Unique `users.auth_identity_id` | Assumption based on one user profile per identity. |
| Current offers | Unique provider offer reference scoped by provider, plus index on expiry/status | Requires confirmation because provider identifiers and refresh model are unknown. |
| Searches | Index current offer/search data by origin, destination/location, relevant dates, and expiry where used | Technical proposal; exact search fields require confirmation. |
| Accommodation pricing | Non-negative check constraints for nightly price and feeding cost; ISO currency code validation approach | Technical proposal; money representation requires confirmation. |
| Controlled categories | Unique category code/name and a bounded/seeded category set | Established that categories are limited; actual list and enforcement method require confirmation. |
| Snapshot integrity | Non-null offer kind, captured timestamp, and snapshot payload; append-only updates enforced in application/service policy | Technical proposal; database-level immutability mechanism requires confirmation. |
| Saved offers | Unique `(user_id, offer identity)` only if duplicate saves are not permitted | Requires confirmation. A provider offer reference alone may be insufficient for snapshots. |
| Saved searches | Index `(user_id, created_at)`; duplicate-search policy requires confirmation | Technical proposal. |
| Personal data | Index `user_id` plus chronological timestamp on trips, saved items, history, and documents as applicable | Technical proposal. |
| Documents | Unique or indexed external storage reference; non-null storage reference and content metadata | Technical proposal; storage-provider key semantics require confirmation. |

## Storage and deletion considerations

Travel-document file contents must be stored outside the relational database. `travel_documents` should retain only metadata such as owner, storage reference, file name/type/size, and lifecycle timestamps. **Requires confirmation:** storage provider, encryption/key-management approach, malware scanning, retention, and deletion behavior.

**Requires confirmation:** cross-module foreign-key deletion actions. In particular, user deletion/deactivation, trip deletion, and external-document cleanup must be defined before migrations are created. Cascading deletion should not be chosen by default where it could erase retained snapshots, history, or external files unexpectedly.

## Database boundary rule

Owning modules create and migrate their own tables. Other modules may rely on documented public services even when database foreign keys connect records. Database constraints protect data integrity; they do not permit direct cross-module repository or ORM access.
