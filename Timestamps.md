## Overview

ADS-B BaseStation Reader does not use one time basis for every timestamp. It distinguishes between:

- **Source timestamps** supplied in BaseStation messages
- **Local observation timestamps** created by the receiving application
- **UTC lifecycle timestamps** used for observation sessions, density snapshots and durable spool records

This page remains useful because those categories are intentionally—or historically—different, and SQLite does not preserve a `DateTime` time-zone offset or `Kind` alongside the stored value.

## Current Timestamp Semantics

| Context                   | Field                 | Time basis                          | Meaning                                                                                  |
| ------------------------- | --------------------- | ----------------------------------- | ---------------------------------------------------------------------------------------- |
| `Message`                 | `Generated`           | Source-provided; conventionally UTC | Generated date and time parsed from the incoming BaseStation message                     |
| `Message`                 | `LastSeen`            | Local                               | Time at which this application received and parsed the message                           |
| `TrackedAircraft`         | `FirstSeen`           | Local                               | Time at which the address was first observed in the current in-memory tracking lifecycle |
| `TrackedAircraft`         | `LastSeen`            | Local                               | Receipt time copied from the most recently processed message                             |
| `AircraftPosition`        | `Timestamp`           | Local                               | Position observation time copied from `TrackedAircraft.LastSeen`                         |
| `SIGHTING` view           | `Timestamp`           | Local                               | Derived from `TrackedAircraft.FirstSeen`; it is not stored separately                    |
| `ApiLogEntry`             | `Timestamp`           | Local                               | Time at which the external API request was logged                                        |
| `ObservationSession`      | `StartedAtUtc`        | UTC                                 | Start of an observation session                                                          |
| `PositionDensitySnapshot` | `CapturedAtUtc`       | UTC                                 | Time at which a density snapshot was captured                                            |
| `SpoolQueueRecord`        | `QueuedAtUtc`         | UTC                                 | Time at which a durable database-write request entered the spool                         |
| `TrackedAircraft`         | `PositionLastUpdated` | Local                               | Simulator-only position-update timing; not stored in SQLite                              |
| `TrackedAircraft`         | `LastNotified`        | Local                               | Notification throttling time; not stored in SQLite                                       |

The BaseStation message contains both generated and logged date/time fields. The parser retains the generated value but deliberately replaces the incoming logged value with `DateTime.Now`, because `LastSeen` represents when this running application observed the aircraft.

The parser reads `Message.Generated` without attaching a .NET `DateTimeKind`. Although BaseStation generated timestamps are normally understood as UTC, consumers should treat this field as a source value rather than relying on its runtime `Kind`.

## Simulator Timestamps

The simulator constructs both BaseStation generated and logged fields from local `DateTime.Now`. A receiver parsing that stream retains the generated value and replaces the logged value with its own local receipt time, just as it does for a physical receiver stream.

## Persistence and Display

SQLite stores these values in `DATETIME` columns but does not retain their time-zone classification. The field contract therefore determines how a value must be interpreted:

- Fields whose names end in `Utc` are UTC and should be marked or interpreted as UTC before conversion.
- Tracking, position, sighting and API-log timestamps are local observation times.
- Incoming message timestamps retain the source representation and should not be assumed to carry a reliable .NET `DateTimeKind`.

The integrated UI presents session and other UTC lifecycle timestamps in the server's local time. Local observation timestamps are displayed as local values. This means the displayed zone is the machine running the Tracker Hub, which may differ from the browser's own time zone when the UI is accessed remotely.

## Guidance for New Fields

New persisted timestamps should normally use UTC, have a name ending in `Utc`, and be created with `DateTime.UtcNow`. Where an offset is part of the information being modelled, prefer `DateTimeOffset` and define its SQLite representation explicitly.

Existing local observation fields are retained for compatibility and should not be silently reinterpreted as UTC. Changing their convention would require an explicit data migration and corresponding updates to parsing, queries, reports and UI formatting.
