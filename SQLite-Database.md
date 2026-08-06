## Overview

ADS-B BaseStation Reader uses a shared SQLite database for observation history, locally managed aviation reference data, lookup audit information and supporting application data. Entity Framework Core defines the model and applies versioned migrations.

The database location is configured through the `ConnectionStrings:BaseStationReaderDB` connection string. The supplied applications use `aircrafttracker.db` in their working directory by default.

## Database Schema

![Database Schema](https://github.com/davewalker5/ADS-B-BaseStationReader/blob/main/Diagrams/database-schema.png)

The current database objects fall into the following groups.

### Observation and Tracking Data

| Object                           | Contents                                                                                                                                                  |
| -------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `SESSION`                        | One observation session, including its name, start time, profile, receiver endpoint and location, tracking limits, included behaviours and optional notes |
| `TRACKED_AIRCRAFT`               | The latest values recorded for an aircraft during a particular observation session                                                                        |
| `POSITION`                       | Timestamped position, altitude and distance observations belonging to a tracked-aircraft record                                                           |
| `POSITION_DENSITY_SNAPSHOT`      | Metadata and geographic bounds for a position-density snapshot captured during a session                                                                  |
| `POSITION_DENSITY_SNAPSHOT_CELL` | The populated geographic bins and counts belonging to a density snapshot                                                                                  |

A session is created when tracking starts. New tracked-aircraft records are associated with that session, and position records are associated with the relevant tracked-aircraft record. This preserves separate observations of the same ICAO address across different sessions.

Position history and position-density snapshots are optional. They are written only when their corresponding tracking settings are enabled. Density snapshot headers and cells are persisted as a single unit and deleting a session also removes its density snapshots and cells.

### Reference Data

| Object         | Contents                                                                            |
| -------------- | ----------------------------------------------------------------------------------- |
| `PROVENANCE`   | Source, dataset, version, URL and licence metadata for persistent reference data    |
| `AIRLINE`      | Airline names and ICAO/IATA codes                                                   |
| `AIRPORT`      | Airport names, ICAO/IATA codes and coordinates                                      |
| `MANUFACTURER` | Aircraft manufacturer definitions                                                   |
| `MODEL`        | Aircraft model names and ICAO/IATA codes, linked to a manufacturer                  |
| `AIRCRAFT`     | Aircraft addresses, registrations, manufacture details and models                   |
| `FLIGHT`       | Callsigns and flight codes linked to an airline and origin and destination airports |

Each reference-data record is linked to a `PROVENANCE` record. This records where retained data came from; it does not itself grant permission to store or reuse that data.

The application resolves aircraft and flight information from this local reference data before attempting a configured transient external lookup.

> [!IMPORTANT]
> Do not use data obtained from an external API to populate ADS-B BaseStation Reader's local reference data without checking the provider's licence and terms of service. Permanent storage, caching, transformation, redistribution or reuse may be restricted.
>
> The presence of an import, lookup or storage feature does not imply that data from a particular source may legally be retained. Users are responsible for ensuring that their use of source data complies with the applicable terms.

### Supporting Data and Views

| Object              | Contents                                                                                      |
| ------------------- | --------------------------------------------------------------------------------------------- |
| `EXCLUDED_ADDRESS`  | Aircraft addresses excluded from derived sightings                                            |
| `EXCLUDED_CALLSIGN` | Callsigns excluded from derived sightings                                                     |
| `API_LOG`           | Audit records describing external API requests and the property used for each lookup          |
| `SIGHTING`          | Read-only view joining tracked observations to matching aircraft and flight reference records |

`SIGHTING` is derived rather than stored. It matches `TRACKED_AIRCRAFT.Address` to `AIRCRAFT.Address` and `TRACKED_AIRCRAFT.Callsign` to `FLIGHT.Callsign`, excluding blank or placeholder addresses and configured exclusions. If duplicate reference records match, the first record by identifier is selected.

Because it is a view, a sighting can change or disappear when tracking records, reference data or exclusions change; it is not a frozen historical copy.

`API_LOG` stores request audit metadata. Business data returned by an API remains transient and is not copied into the reference tables or used to populate a persistent response cache.

## Database Creation and Migration

The Terminal tracker, integrated Tracker Hub, Lookup and Data Import Tool, and Spool Replayer apply pending Entity Framework Core migrations when they start. This creates the database when it is absent and upgrades an older schema before the application accesses it.

The integrated Tracker Hub also enables SQLite WAL journal mode and configures a five-second busy timeout at startup. WAL permits readers to continue while the application's single writer commits changes.

## Data Import

The Lookup and Data Import Tool can import locally managed definitions for:

- Airlines
- Airports
- Manufacturers
- Aircraft models
- Aircraft
- Flights

Imported rows reference an existing provenance source and are stored persistently. Related datasets must be imported in dependency order; see [Command Line Lookup and Data Import Tool](Lookup%20and%20Data%20Import%20Tool.md) for file formats and relationships.

Import is deliberately separate from external API lookup. API responses may be represented as in-memory domain objects for the current operation, but are not automatically written to or used to update the local reference tables.

> [!IMPORTANT]
> Do not use data obtained from an external API to populate ADS-B BaseStation Reader's local reference data without checking the provider's licence and terms of service. Permanent storage, caching, transformation, redistribution or reuse may be restricted.
>
> The presence of an import, lookup or storage feature does not imply that data from a particular source may legally be retained. Users are responsible for ensuring that their use of source data complies with the applicable terms.

## Tracking Records and Locking

An ICAO 24-bit address identifies an aircraft, but the same address may be observed repeatedly over time. A `TRACKED_AIRCRAFT` record therefore represents an address within one observation session rather than a permanent aircraft identity.

Within a session, persistence looks for the most recent record with the same address:

1. If the record is still within the configured lock timeout, subsequent updates continue to use it.
2. If its last-seen time exceeds the timeout, it is marked `Locked` and is no longer eligible for updates.
3. A later observation then creates a new tracked-aircraft record.
4. A new observation session always creates session-specific tracking records, even for addresses seen in an earlier session.

The timeout check is performed when persistence next tries to resolve that address; there is no separate database lock-timer process.

## Durable Serial Writing

[SQLite](https://sqlite.org/index.html) permits multiple readers but only one writer at a time. Tracker events can generate aircraft updates, position observations and density snapshots in rapid succession, so the tracking applications do not write those objects concurrently.

Persistence uses a durable, file-backed FIFO spool:

1. Supported objects are serialized to the spool in their original order.
2. The `ContinuousWriter` takes one entry at a time and performs the corresponding database operation.
3. After a database attempt reaches an outcome, the entry is acknowledged and removed from the spool.
4. If processing is interrupted before the database attempt completes, the unacknowledged entry remains available for a later run.

The configured `SpoolFolder` is resolved relative to the SQLite database directory unless it is an absolute path. `FlushWhileActive` controls whether writes are processed during tracking, and `FlushOnStop` controls whether pending entries are drained when tracking stops. The standalone Spool Replayer can process entries left in the spool after an interrupted or deliberately deferred run.

This design preserves write ordering, prevents competing application writer tasks, and allows queued work to survive process interruption. A database operation that completes with an error is logged and its spool entry is discarded so that it cannot block later entries indefinitely.

## Querying the Database

The integrated UI provides bounded, read-only browsing of sessions, tracking records and positions. External SQLite tools can also inspect the database; use read-only connections where possible and avoid manual writes while an application is tracking.

For example:

```sql
SELECT *
FROM AIRCRAFT
WHERE Address = '3949F8';
```

If another client manages journal settings, WAL should be selected for the database rather than repeatedly changed during active tracking. Back up the database and its `-wal` and `-shm` files together when WAL contains uncheckpointed changes.
