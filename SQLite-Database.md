## Database Schema

![Database Schema](https://github.com/davewalker5/ADS-B-BaseStationReader/blob/main/Diagrams/database-schema.png)

## Live Tracking Data

Live tracking data is derived from BaseStation messages received by ADS-B BaseStation Reader and is written to the following tables:

| Table Name       | Contents                                                                          |
| ---------------- | --------------------------------------------------------------------------------- |
| TRACKED_AIRCRAFT | Aircraft 24-bit ICAO address and latest tracking details for an observed aircraft |
| POSITION         | Timestamped position records, including latitude, longitude and altitude changes  |

Each aircraft tracked during a session has a record in the `TRACKED_AIRCRAFT` table. The record is created when the aircraft is first seen and updated as further messages are received.

When position tracking is enabled, new records are written to the `POSITION` table as position or altitude changes are reported, providing a history of the aircraft's movement.

Recording of position data can be enabled or disabled through the tracking application configuration and command-line options.

## Reference and Sighting Data

The database also contains locally managed reference data and a derived sighting view:

| Object Name  | Contents                                                                               |
| ------------ | -------------------------------------------------------------------------------------- |
| AIRCRAFT     | Aircraft registration and manufacturing details                                        |
| MODEL        | Aircraft model codes and names                                                         |
| MANUFACTURER | Aircraft manufacturer details                                                          |
| FLIGHT       | Flight identifiers, number and route                                                   |
| AIRLINE      | Airline codes and names                                                                |
| SIGHTING     | View of tracked observations that match the current aircraft and flight reference data |

Reference data in these tables is managed locally and may be populated through the application's supported import mechanisms.

ADS-B BaseStation Reader preferentially uses this locally stored reference data when resolving tracked aircraft and flight details.

`SIGHTING` is read-only. It joins each `TRACKED_AIRCRAFT` record to the current `AIRCRAFT` and `FLIGHT` definitions using address and callsign. A sighting therefore changes or disappears when its tracking or reference data changes; it is not a frozen historical copy.

External API responses may be used transiently during a lookup where local data is unavailable, but API-returned business data is not written to the reference tables or used to populate a persistent cache.

> [!IMPORTANT]
> Do not use data obtained from an external API to populate ADS-B BaseStation Reader's local reference data or caches without checking the provider's licence and terms of service to ensure that permanent storage, caching, transformation, or reuse of the returned data is permitted.
>
> The presence of an import, lookup, or storage feature in ADS-B BaseStation Reader does not imply that data from any particular source may legally be retained, transformed, redistributed, or reused. Users are responsible for ensuring that their use of source data complies with the applicable terms.

## Database Management

The application uses Entity Framework Core for database creation and schema management.

Both the tracking application and Lookup Tool apply the latest database migrations on startup.

This will:

* Create the database if it does not already exist
* Apply any outstanding schema changes

## Data Import

The Lookup Tool provides options to import locally managed reference data, including:

* Airlines
* Manufacturers
* Aircraft models
* Aircraft
* Flight number/callsign mappings

Imported data is stored in the local database and is used preferentially when resolving tracked aircraft and flights.

The import mechanisms are deliberately independent of the external API integrations. Data should only be imported from sources whose licence and terms permit local retention and reuse.

External API responses are not used automatically to populate or update the local reference tables.

## Transient API Data

Where a lookup cannot be satisfied from locally stored reference data, a configured external API may be queried where supported.

Business data returned by an API is treated as transient:

* It may be parsed and represented as in-memory domain objects
* It may be used during the current lookup operation
* It is not written to the local reference database
* It is not used to populate or update persistent caches
* It is discarded when the operation completes

This separation keeps persisted reference data distinct from transient third-party API responses and allows the application to respect provider-specific licence and terms-of-service restrictions.

## Record Locking

The [ICAO 24-bit address](https://en.wikipedia.org/wiki/Aviation_transponder_interrogation_modes) is used as the identifier for an aircraft when writing tracking updates to the database.

Consequently, if an aircraft goes out of range and later comes back into range, the same ICAO address may be observed again even though the later observation may represent a different flight or session.

Further, from [this article](https://en.wikipedia.org/wiki/Aviation_transponder_interrogation_modes):

> Mode S equipped aircraft are assigned a unique ICAO 24-bit address or (informally) Mode-S "hex code" upon national registration and this address becomes a part of the aircraft's Certificate of Registration. Normally, the address is never changed, however, the transponders are reprogrammable and, occasionally, are moved from one aircraft to another (presumably for operational or cost purposes), either by maintenance or by changing the appropriate entry in the aircraft's Flight management system.

The record for a given ICAO address should only be updated while it represents the current observation.

Once an aircraft passes out of range, or when a new tracking session is started, a later observation of the same address should result in a new tracking record rather than updating an old one.

This is managed using the `Locked` status:

* When an aircraft moves out of range and is removed from the tracking collection, a lock timer begins
* If the aircraft is seen again within the timeout period, the existing record remains available for update
* Once the timeout is reached, the record is locked
* Any later observation of the same ICAO address results in a new tracking record
* When the `ContinuousWriter` starts, it queues updates to mark any previously unlocked records as locked before accepting new tracking updates

Records marked as `Locked` are not considered candidates for further tracking updates.

## Serial Writing

[SQLite](https://sqlite.org/index.html) is used as the database management system.

SQLite supports multiple concurrent readers but only a single writer at a time.

The `AircraftTracker` can generate multiple persistence requests in rapid succession through its event notifications. Writing directly from those event handlers could result in concurrent write attempts and `database is locked` errors.

ADS-B BaseStation Reader therefore uses asynchronous serial writing:

1. Database actions are placed into a FIFO queue
2. The `ContinuousWriter` processes queued actions
3. Actions are executed one at a time
4. Write ordering is preserved

This architecture avoids concurrent-writer conflicts and separates database persistence from the components that generate tracking events.

## Querying the Database

When querying the database while the tracking application is running, WAL journal mode should be used to reduce conflicts between readers and the application's writer.

The following example enables WAL mode and lists locally stored aircraft reference records matching a specified ICAO 24-bit address:

```sql
PRAGMA journal_mode=WAL;

SELECT *
FROM AIRCRAFT
WHERE Address = '3949F8';
```
