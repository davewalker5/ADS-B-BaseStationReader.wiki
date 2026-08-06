## Overview

The **Tracker Hub** hosts the browser-based **Integrated UI** for ADS-B BaseStation Reader and exposes a **SignalR hub** through which compatible clients can receive live tracked-aircraft updates.

The Integrated UI brings together the main workflows involved in observing, inspecting, enriching, and analysing aircraft received by the tracker. Its primary navigation follows four areas:

1. **Live Tracker** — prepare and run an observation session, monitor aircraft, use receiver-centred radar, and review the current session
2. **Lookup** — investigate aircraft and flights, airport schedules, routes, and aviation weather
3. **Database** — browse previous observation sessions and search their tracking records
4. **Reference Data** — import locally retained reference data, record its provenance, and maintain aircraft, airline, airport, flight, manufacturer, and model records

The UI is hosted directly by the Tracker Hub, so starting the Tracker Hub also starts the browser application.

The Integrated UI is an interactive server-rendered Blazor application. Its live-aircraft service subscribes directly to the in-process tracking runtime and maintains state for each browser circuit. It does not consume the public aircraft SignalR hub. That hub remains available as a separate integration surface for external clients.

The SignalR hub is available at:

```text
/hubs/aircraft
```

The Integrated UI complements rather than replaces the other applications and tools in the project. The Console Application, Simulator, command-line Lookup and Data Import Tool, Flight Recorder, Spool Replayer, and reporting notebooks remain independently useful.

## Starting the UI and Tracker Hub

Before starting the Tracker Hub, make sure that an ADS-B message source is available and broadcasting BaseStation-format messages on the configured host and port.

From a terminal, change to the Tracker Hub project directory:

```bash
cd BaseStationReader.TrackerHub
```

Then start the application:

```bash
dotnet run
```

The terminal output shows the address and port on which the application is listening. For example:

```text
Now listening on: https://0.0.0.0:5001
```

Open a browser and browse to the local machine using the configured port:

```text
https://localhost:5001
```

The Integrated UI opens on **Live Tracker > Session**.

Use **Ctrl+C** or press **Esc** in the Tracker Hub terminal to stop the application gracefully.

## Configuration

Tracker Hub uses the same underlying tracking configuration as the console-based Tracker application.

The environment-appropriate `appsettings` file controls settings including:

- BaseStation message-source host and port
- Receiver latitude, longitude, and elevation
- HTTP and HTTPS endpoints exposed by Kestrel
- Aircraft lifecycle and removal timeouts
- Tracking profiles, behaviours, and limits
- Tracking database configuration
- Durable spool, continuous and deferred database-writing options
- Integrated UI settings
- Radar defaults
- Optional Mapbox configuration
- External aviation and weather API services
- API rate limits and endpoint configuration

For local development this will normally be:

```text
BaseStationReader.TrackerHub/appsettings.Development.json
```

Deployment environments may override appropriate settings using environment variables.

Persistence requests use the durable file-backed spool shared with the Console Application and Spool Replayer. Writes can be drained while a session is active or deliberately deferred. When a session ends with pending requests and stop-time flushing is enabled, the UI offers to flush them with progress reporting or retain them for later replay; an in-progress flush can be cancelled without deleting the remaining queued records.

Before starting the application, make sure that:

1. The configured BaseStation host and port match the ADS-B message source.
2. The configured receiver position is correct for distance and bearing calculations.
3. Kestrel exposes the required application port.
4. Any configured external services have appropriate credentials and endpoint settings.
5. External data is used only in accordance with the provider's current licence and terms.

## Navigating the Integrated UI

Each primary navigation area contains tabs for its major functions:

| Area               | Tabs                                                                             |
| ------------------ | -------------------------------------------------------------------------------- |
| **Live Tracker**   | Session, Tracking, Radar, Position Density, Summary                              |
| **Lookup**         | Aircraft and Flights, Schedule, Route, Weather                                   |
| **Database**       | Sessions, Tracking Records, Session Editor                                       |
| **Reference Data** | Import, Provenance, Aircraft, Airlines, Airports, Flights, Manufacturers, Models |

Several views provide contextual links that carry the current aircraft, flight, airport, or session into the next part of the workflow:

| Starting point         | Link              | Destination and result                                                                  |
| ---------------------- | ----------------- | --------------------------------------------------------------------------------------- |
| Live Tracker row       | Callsign          | Opens **Database > Tracking Records** with the callsign filter applied                  |
| Live Tracker row       | ICAO address      | Opens **Database > Tracking Records** with the aircraft-address filter applied          |
| Live Tracker row       | Distance          | Opens **Live Tracker > Radar** with that aircraft selected                              |
| Live Tracker row       | Lookup            | Opens **Lookup > Aircraft and Flights**, populates the identifiers, and runs the lookup |
| Radar aircraft details | Lookup            | Opens **Lookup > Aircraft and Flights** for the selected target                         |
| Database session       | Records           | Opens **Database > Tracking Records** filtered to that session                          |
| Schedule row           | Airport IATA code | Opens **Lookup > Weather**, resolves the airport, selects METAR, and runs the lookup    |
| Schedule row           | Route             | Opens **Lookup > Route**, populates both endpoints, and plots the route                 |

Aircraft and Flights, Schedule, and Weather retain their most recently submitted criteria while the current browser UI session remains active. Returning to one of these tabs restores the criteria and repeats the lookup.

This state is scoped to the current Blazor circuit and held only in Tracker Hub process memory. It is not written to browser storage, files, or the database, and is lost when the UI session ends or Tracker Hub restarts.

Separate Wiki pages describe each of the major functional areas:

- [Integrated UI Live Tracker](Integrated%20UI%20Live%20Tracker.md)
- [Integrated UI Lookup](Integrated%20UI%20Lookup.md)
- [Integrated UI Database](Integrated%20UI%20Database.md)
- [Integrated UI Reference Data](Integrated%20UI%20Reference%20Data.md)

## SignalR Hub

Tracker Hub exposes its live aircraft feed at:

```text
/hubs/aircraft
```

Compatible applications can connect independently of the Integrated UI.

The hub supports the normal SignalR JSON protocol and the optional MessagePack protocol configured by Tracker Hub. When a client connects, the server sends an initial aircraft snapshot followed by the effective tracking options.

| Message           | Data                               | Description                                                                           |
| ----------------- | ---------------------------------- | ------------------------------------------------------------------------------------- |
| `snapshot`        | Collection of `TrackedAircraftDto` | Authoritative point-in-time live-aircraft state sent when the client connects         |
| `trackingOptions` | `TrackingOptions`                  | Effective tracking and receiver options sent when the client connects                 |
| `trackingReset`   | `TrackingOptions`                  | Session or profile boundary; clients should clear stale state and use the new options |
| `aircraftUpdate`  | `TrackedAircraftDto`               | An aircraft has been added or updated                                                 |
| `aircraftRemoved` | `TrackedAircraftDto`               | An aircraft has been removed from the live tracking collection                        |

Clients should maintain their current-aircraft view by:

1. Replacing local state with the initial `snapshot`.
2. Applying each `aircraftUpdate` to the aircraft identified by its ICAO address.
3. Removing the corresponding aircraft when `aircraftRemoved` is received.
4. Clearing session-specific state when `trackingReset` is received.

SignalR represents current live state. Historical tracking records are stored separately in SQLite.

### Hub Methods and Client Recovery

The hub exposes two methods that external clients can invoke:

| Method               | Result                             | Purpose                                                   |
| -------------------- | ---------------------------------- | --------------------------------------------------------- |
| `GetCurrentAircraft` | Collection of `TrackedAircraftDto` | Retrieve the authoritative current live-aircraft snapshot |
| `GetTrackingOptions` | `TrackingOptions`                  | Retrieve the current receiver and tracking options        |

Live events pass through a bounded bridge before SignalR publication so external delivery cannot create unbounded asynchronous work. Under sustained pressure, the bridge may discard its oldest pending event rather than block tracking. Clients should therefore treat event messages as incremental notifications rather than a durable event log.

After reconnecting, and whenever an authoritative resynchronisation is required, a client should replace its local collection with `GetCurrentAircraft` and refresh its options with `GetTrackingOptions`. A newly established connection also receives `snapshot` and `trackingOptions` automatically.

The Integrated UI's connection indicator describes its circuit-local live-aircraft service, not a connection from the UI to `/hubs/aircraft`.

## Relationship to Other Applications

The Integrated UI and Tracker Hub provide a unified operational interface, but ADS-B BaseStation Reader remains modular.

### Console Application

The Console Application remains useful for terminal-based monitoring, Raspberry Pi deployments, lightweight tracking, and minimal-resource environments. It uses the same underlying tracking architecture and configuration concepts.

### Simulator

The Simulator remains a separate BaseStation-format message source and can replace live traffic for development, UI validation, lifecycle testing, and persistence testing.

### Flight Recorder

[Flight Recorder](https://github.com/davewalker5/FlightRecorder) remains a separate application for manually curated aircraft sightings. It can consume live information from Tracker Hub through SignalR, but its stored sightings remain separate from Tracker Hub tracking records.

### Command-Line Lookup and Data Import Tool

The standalone Lookup and Data Import Tool remains useful for command-line lookup, bulk imports and independent administration workflows. Equivalent or related capabilities are also available through the Integrated UI.

### Spool Replayer

The Spool Replayer can drain durable persistence requests outside Tracker Hub. It provides a recovery path for interrupted sessions and supports configurations that deliberately defer SQLite writes.

### Reporting Notebooks

The reporting notebooks remain available for experimental analysis, custom reporting, new visualisations, standalone exports, and investigations beyond the scope of the main UI.

Mature analysis features can move into the Integrated UI without turning it into a general-purpose BI or notebook environment.
