# Module Boundaries

The table below records the intended responsibility and logical data ownership of each required module. Entity names are proposed data-model names, not implemented tables. Specific foreign keys and unresolved details are documented in [database-design.md](database-design.md).

| Module | Responsibilities | Owns | May access through interfaces | Dependencies |
| --- | --- | --- | --- | --- |
| Auth | Local email/password authentication, email verification, and server-managed revocable sessions. | Local authentication identities, password hashes, verification tokens, and sessions. External identity providers are outside MVP scope. | User-profile provisioning or lookup from Users. | Users for associating an identity with a user profile (exact creation flow requires confirmation). |
| Users | User profile and user-facing account data. | User profiles and user-owned profile settings, if introduced. | Authenticated identity from Auth. | Auth. |
| Flights | Search and expose provider-supplied flight offers, including change/expiry status; retain submitted-search and captured result records when required by authenticated history. | Flight searches, temporary current offers, and search-result records. | Auth state when an authenticated-only operation needs identity; consumers receive offer and search-result read snapshots. | Auth only where identity is necessary; Saved and Trips consume its public offer interface; History consumes its search-record interface. |
| Accommodations | Search and expose provider-supplied accommodation offers and pricing; retain submitted-search and captured result records when required by authenticated history. Accommodation pricing includes nightly price and feeding cost; transport pricing is outside this module's scope. | Accommodation searches, temporary current offers, and search-result records. | Auth state when needed; consumers receive offer and search-result read snapshots. | Auth only where identity is necessary; Saved and Trips consume its public offer interface; History consumes its search-record interface. |
| Explore | Nearby recommendations and popular attractions, using a limited set of recommendation categories. | Recommendation categories, attractions, and recommendation associations or curated data. | Location/search context supplied as a value by callers; no direct ownership of user/trip data. | May accept read-only caller context from Users, Trips, Flights, or Accommodations; exact dependencies require confirmation. |
| Trips | User trips and preservation of the offers selected for a trip. | Trips and immutable trip-offer snapshots. | User existence/authorization from Users/Auth; selected offer snapshots from Flights and Accommodations. | Auth, Users, Flights, Accommodations. |
| Saved | Persistent saved offers and saved searches for authenticated users. | Saved offers, their preserved snapshots, and saved searches. | User authorization from Auth/Users; offer/search snapshot read models from Flights and Accommodations. | Auth, Users, Flights, Accommodations. |
| History | Persistent personal history for authenticated users' successful submitted flight and accommodation searches. | History entries that explicitly reference the relevant search and its retained result records. | User authorization from Auth/Users; authenticated-search records from Flights and Accommodations. | Auth, Users, Flights, Accommodations. |
| Travel Documents | Manage optional personal travel-document metadata, storage references, access rules, and document lifecycle. | Travel document metadata and external storage references. File bytes are not stored in PostgreSQL. | User authorization from Auth/Users; a same-owner trip association from Trips when requested. | Auth, Users, Trips. |

## Interface expectations

Public module interfaces should be intentionally named around business capabilities—for example, `get_offer_snapshot`, `save_offer`, or `create_trip_from_selection`—rather than exposing repositories or ORM entities. The names here are illustrative technical proposals, not agreed API names.

### Auth and Users

Auth can validate an authenticated principal for another module. Users can return a user profile reference after its own ownership and authorization rules have been applied. No other module should read identity or user-profile tables directly.

### Offer-owning modules

Flights and Accommodations provide a current offer view and, when requested for a persistent operation, a self-contained snapshot of the selected offer. Consumers must not retain a live foreign-key dependency on mutable provider-offer rows when the product requires preservation.

### Personal modules

Saved, Trips, History, and Travel Documents require authenticated-user authorization for their persistent personal data. They use Auth/Users interfaces to resolve the acting user; they do not make authentication decisions themselves.

## Dependency direction

```text
Auth -> Users
Flights, Accommodations -> public offer interfaces -> Saved, Trips
Flights, Accommodations -> public submitted-search/result interfaces -> History
Auth + Users -> authorization/identity interfaces -> Saved, Trips, History, Travel Documents
Trips -> optional same-owner association interface -> Travel Documents
Explore <- read-only context values from callers (exact integration requires confirmation)
```

Arrows describe allowed use of a public interface, not direct table access. The precise API layer and service signatures should be designed before implementation.
