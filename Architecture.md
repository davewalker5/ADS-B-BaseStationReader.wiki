![Application Schematic](https://github.com/davewalker5/ADS-B-BaseStationReader/blob/main/Diagrams/application-schematic.png)

- The following illustrates the message flow through the system:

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
- Optional local reference data and external services can enrich raw aircraft addresses and callsigns with recognisable aircraft and flight information

A supplied simulator can replace the live BaseStation source for development and testing.
