![Application Schematic](https://github.com/davewalker5/ADS-B-BaseStationReader/blob/main/Diagrams/application-schematic.png)

## Core Tracking Architecture

The following illustrates the message flow through the system:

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
    ├── Live UI / SignalR
    └── Persistence Queue
             ↓
       Serial SQLite Writer
```

The main processing stages are:

- An RTL-SDR receiver captures aircraft transmissions
- dump1090 decodes those transmissions and exposes a BaseStation-format TCP stream
- The Message Reader consumes the stream and publishes incoming messages
- The Aircraft Tracker parses the messages and maintains the current state of observed aircraft
- Aircraft-added, aircraft-updated and aircraft-removed events drive live presentation and persistence
- Database writes are queued and processed serially to avoid SQLite write contention

The tracking core is deliberately decoupled from presentation and persistence. The same aircraft lifecycle and event model therefore supports the integrated browser UI, console tracker, SignalR clients and database persistence without duplicating tracking logic.

A supplied simulator can replace the live BaseStation source for development and testing.


## Reference and Enrichment

Tracking data and reference/enrichment data are deliberately kept conceptually separate.

Observed aircraft may be resolved using locally managed reference data including aircraft, manufacturers, models, airlines, airports and flight mappings.

Local reference data is preferred before optional external services are consulted. External API results are transient and are not used to populate or update the local reference database.

Imported reference data is associated with provenance describing its source, dataset, version and licence.

The integrated UI provides the workflows for managing this reference data, provenance, imports and transient lookup, while the tracking core remains independent of those enrichment processes.
