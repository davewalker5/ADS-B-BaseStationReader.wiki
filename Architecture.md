![Application Schematic](https://github.com/davewalker5/ADS-B-BaseStationReader/blob/main/Diagrams/application-schematic.png)

## Core Tracking Architecture

The following illustrates the live tracking and persistence flow:

```text
RTL-SDR
    ↓
dump1090
    ↓
BaseStation TCP stream
    ↓
Message Reader
    ↓
Aircraft Tracker
    ↓
Tracker Controller / Observation Session
    ├── Ordered lifecycle events ──→ Live UI / SignalR
    ├── Accepted positions ─────→ Position-density snapshots
    └── Persistence requests
             ↓
       File-backed FIFO spool
             ↓
       Serial SQLite writer
       (tracking application
        or Spool Replayer)
             ↓
          SQLite database
```

The main processing stages are:

- An RTL-SDR receiver captures aircraft transmissions
- dump1090 decodes those transmissions and exposes a BaseStation-format TCP stream
- The Message Reader consumes the stream and publishes incoming messages in source order
- The Aircraft Tracker parses the messages and maintains the current state of observed aircraft
- The Tracker Controller owns the observation-session lifecycle, applies tracking criteria and routes aircraft lifecycle events to presentation and persistence
- Aircraft-added, aircraft-updated and aircraft-removed events drive the live presentation; subscribers are invoked in registration order on the publishing path, providing deterministic ordering and backpressure
- Accepted positions can also feed the periodic position-density aggregator; complete session snapshots are published to the live UI and, when enabled, queued for persistence
- Persistence requests are written to a durable, file-backed FIFO and processed serially to avoid SQLite write contention

The tracking core is deliberately decoupled from presentation and persistence. The same aircraft lifecycle and event model therefore supports the integrated browser UI, console tracker, SignalR clients and database persistence without duplicating tracking logic.

A supplied simulator can replace the live BaseStation source for development and testing.


## Observation Sessions

Each tracking run is represented by an observation session created before message processing starts. The session captures the effective profile and receiver details and scopes every tracked-aircraft record, aircraft position and position-density snapshot produced by that run.

Tracked aircraft and positions carry the session identifier across the asynchronous persistence boundary. The writer resolves a position's parent aircraft using both its address and session, preventing observations from different runs being associated with one another.


## Durable Persistence Pipeline

The persistence boundary is a custom spool abstraction backed by DiskQueue. Requests are serialized as self-contained records and flushed to disk when enqueued. The FIFO currently carries:

- Tracked-aircraft snapshots
- Aircraft positions
- Complete position-density snapshots

Keeping aircraft writes ahead of their related positions, and density snapshots behind the positions they summarize, makes FIFO order part of the persistence contract. A single continuous writer drains the spool and performs SQLite writes one at a time.

Queue draining is configurable. Writes may be processed continuously while tracking is active, or all database work may be deferred until the session ends or a later replay. At session completion the queue can be retained, flushed with progress reporting, or have an in-progress flush cancelled. Cancellation leaves unprocessed records on disk.

The standalone Spool Replayer drains the same queue outside the tracking applications. This provides a recovery path after an interrupted run and supports deliberately deferred database writes.

Once a database attempt reaches an outcome, its spool record is acknowledged, including failed attempts; failures are logged and discarded so a bad record cannot block the FIFO. An interrupted attempt is not acknowledged and therefore remains available for a later drain.


## Reference and Enrichment

Tracking data and reference/enrichment data are deliberately kept conceptually separate.

Observed aircraft may be resolved using locally managed reference data including aircraft, manufacturers, models, airlines, airports and flight mappings.

Local reference data is preferred before optional external services are consulted. External API results are transient and are not used to populate or update the local reference database.

Imported reference data is associated with provenance describing its source, dataset, version and licence.

The integrated UI provides the workflows for managing this reference data, provenance, imports and transient lookup, while the tracking core remains independent of those enrichment processes.
