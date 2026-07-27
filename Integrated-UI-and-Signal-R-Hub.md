## Overview## Overview

The **Tracker Hub** hosts the browser-based **Integrated UI** for ADS-B BaseStation Reader and exposes a **SignalR hub** through which compatible clients can receive live tracked-aircraft updates.

The Integrated UI brings together the main workflows involved in observing, inspecting, enriching, and analysing aircraft received by the tracker. Its primary navigation follows four areas:

1. **Live Tracker** — prepare and run an observation session, monitor aircraft, use receiver-centred radar, and review the current session
2. **Lookup** — investigate aircraft and flights, airport schedules, routes, and aviation weather
3. **Database** — browse previous observation sessions and search their tracking records
4. **Reference Data** — import locally retained reference data, record its provenance, and maintain aircraft, airline, airport, flight, manufacturer, and model records

The UI is hosted directly by the Tracker Hub, so starting the Tracker Hub also starts the browser application.

The SignalR hub is available at:

```text
/hubs/aircraft
```

The Integrated UI complements rather than replaces the other applications and tools in the project. The Console Tracker, Simulator, Lookup Tool, Flight Recorder, and reporting notebooks remain independently useful.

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

Use **Ctrl+C** in the Tracker Hub terminal to stop the application.

## Configuration

Tracker Hub uses the same underlying tracking configuration as the console-based Tracker application.

The environment-appropriate `appsettings` file controls settings including:

- BaseStation message-source host and port
- Receiver latitude, longitude, and elevation
- HTTP and HTTPS endpoints exposed by Kestrel
- Aircraft lifecycle and removal timeouts
- Tracking profiles, behaviours, and limits
- Tracking database configuration
- Continuous database-writing options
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

Before starting the application, make sure that:

1. The configured BaseStation host and port match the ADS-B message source.
2. The configured receiver position is correct for distance and bearing calculations.
3. Kestrel exposes the required application port.
4. Any configured external services have appropriate credentials and endpoint settings.
5. External data is used only in accordance with the provider's current licence and terms.

## Navigating the Integrated UI

Each primary navigation area contains tabs for its major functions:

| Area               | Tabs                                                                     |
| ------------------ | ------------------------------------------------------------------------ |
| **Live Tracker**   | Session, Tracking, Radar, Summary                                        |
| **Lookup**         | Aircraft and Flights, Schedule, Route, Weather                           |
| **Database**       | Sessions, Tracking Records, Session Editor                               |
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

This state is held only in the Tracker Hub process for the current UI session. It is not written to browser storage, files, or the database, and is lost when the session ends.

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

| Message           | Data                 | Description                                                    |
| ----------------- | -------------------- | -------------------------------------------------------------- |
| `aircraftUpdate`  | `TrackedAircraftDto` | An aircraft has been added or updated                          |
| `aircraftRemoved` | `TrackedAircraftDto` | An aircraft has been removed from the live tracking collection |

Clients should maintain their current-aircraft view by:

1. Applying each `aircraftUpdate` to the aircraft identified by its ICAO address.
2. Removing the corresponding aircraft when `aircraftRemoved` is received.

SignalR represents current live state. Historical tracking records are stored separately in SQLite.

### Connection Recovery

The Integrated UI automatically attempts to recover from temporary interruptions to its live SignalR connection.

While reconnecting:

- The last known aircraft state may remain visible.
- The connection indicator shows that the feed is not currently live.
- Current Hub state is refreshed when the connection is restored.

This prevents the browser from indefinitely displaying aircraft that disappeared while the connection was unavailable.

## Relationship to Other Applications

The Integrated UI and Tracker Hub provide a unified operational interface, but ADS-B BaseStation Reader remains modular.

### Console Tracker

The Console Tracker remains useful for terminal-based monitoring, Raspberry Pi deployments, lightweight tracking, and minimal-resource environments. It uses the same underlying tracking architecture and configuration concepts.

### Simulator

The Simulator remains a separate BaseStation-format message source and can replace live traffic for development, UI validation, lifecycle testing, and persistence testing.

### Flight Recorder

[Flight Recorder](https://github.com/davewalker5/FlightRecorder) remains a separate application for manually curated aircraft sightings. It can consume live information from Tracker Hub through SignalR, but its stored sightings remain separate from Tracker Hub tracking records.

### Lookup Tool

The standalone Lookup Tool remains useful for command-line and independent lookup workflows. Equivalent or related capabilities are also available through the Integrated UI.

### Reporting Notebooks

The reporting notebooks remain available for experimental analysis, custom reporting, new visualisations, standalone exports, and investigations beyond the scope of the main UI.

Mature analysis features can move into the Integrated UI without turning it into a general-purpose BI or notebook environment.

The **Tracker Hub** hosts the browser-based **Integrated UI** for ADS-B BaseStation Reader and exposes a **SignalR hub** through which compatible clients can receive live tracked-aircraft updates.

The Integrated UI brings together the main workflows involved in observing, inspecting, enriching, and analysing aircraft received by the tracker. Its primary navigation follows four areas:

1. **Live Tracker** — prepare and run an observation session, monitor aircraft, use receiver-centred radar, and review the current session
2. **Lookup** — investigate aircraft and flights, airport schedules, routes, and aviation weather
3. **Database** — browse previous observation sessions and search their tracking records
4. **Reference Data** — import locally retained reference data, record its provenance, and maintain aircraft, airline, airport, flight, and manufacturer records

The UI is hosted directly by the Tracker Hub, so starting the Tracker Hub also starts the browser application.

The SignalR hub is available at:

```text
/hubs/aircraft
```

The Integrated UI complements rather than replaces the other applications and tools in the project. The Console Tracker, Simulator, Lookup Tool, Flight Recorder, and reporting notebooks remain independently useful.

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

Use **Ctrl+C** in the Tracker Hub terminal to stop the application.

## Configuration

Tracker Hub uses the same underlying tracking configuration as the console-based Tracker application.

The environment-appropriate `appsettings` file controls settings including:

- BaseStation message-source host and port
- Receiver latitude, longitude, and elevation
- HTTP and HTTPS endpoints exposed by Kestrel
- Aircraft lifecycle and removal timeouts
- Tracking profiles, behaviours, and limits
- Tracking database configuration
- Continuous database-writing options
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

Before starting the application, make sure that:

1. The configured BaseStation host and port match the ADS-B message source.
2. The configured receiver position is correct for distance and bearing calculations.
3. Kestrel exposes the required application port.
4. Any configured external services have appropriate credentials and endpoint settings.
5. External data is used only in accordance with the provider's current licence and terms.

## Navigating the Integrated UI

Each primary navigation area contains tabs for its major functions:

| Area               | Tabs                                                                     |
| ------------------ | ------------------------------------------------------------------------ |
| **Live Tracker**   | Session, Tracking, Radar, Summary                                        |
| **Lookup**         | Aircraft and Flights, Schedule, Route, Weather                           |
| **Database**       | Sessions, Tracking Records, Session Editor                               |
| **Reference Data** | Import, Provenance, Aircraft, Airlines, Airports, Flights, Manufacturers |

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

This state is held only in the Tracker Hub process for the current UI session. It is not written to browser storage, files, or the database, and is lost when the session ends.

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

| Message           | Data                 | Description                                                    |
| ----------------- | -------------------- | -------------------------------------------------------------- |
| `aircraftUpdate`  | `TrackedAircraftDto` | An aircraft has been added or updated                          |
| `aircraftRemoved` | `TrackedAircraftDto` | An aircraft has been removed from the live tracking collection |

Clients should maintain their current-aircraft view by:

1. Applying each `aircraftUpdate` to the aircraft identified by its ICAO address.
2. Removing the corresponding aircraft when `aircraftRemoved` is received.

SignalR represents current live state. Historical tracking records are stored separately in SQLite.

### Connection Recovery

The Integrated UI automatically attempts to recover from temporary interruptions to its live SignalR connection.

While reconnecting:

- The last known aircraft state may remain visible.
- The connection indicator shows that the feed is not currently live.
- Current Hub state is refreshed when the connection is restored.

This prevents the browser from indefinitely displaying aircraft that disappeared while the connection was unavailable.

## Relationship to Other Applications

The Integrated UI and Tracker Hub provide a unified operational interface, but ADS-B BaseStation Reader remains modular.

### Console Tracker

The Console Tracker remains useful for terminal-based monitoring, Raspberry Pi deployments, lightweight tracking, and minimal-resource environments. It uses the same underlying tracking architecture and configuration concepts.

### Simulator

The Simulator remains a separate BaseStation-format message source and can replace live traffic for development, UI validation, lifecycle testing, and persistence testing.

### Flight Recorder

[Flight Recorder](https://github.com/davewalker5/FlightRecorder) remains a separate application for manually curated aircraft sightings. It can consume live information from Tracker Hub through SignalR, but its stored sightings remain separate from Tracker Hub tracking records.

### Lookup Tool

The standalone Lookup Tool remains useful for command-line and independent lookup workflows. Equivalent or related capabilities are also available through the Integrated UI.

### Reporting Notebooks

The reporting notebooks remain available for experimental analysis, custom reporting, new visualisations, standalone exports, and investigations beyond the scope of the main UI.

Mature analysis features can move into the Integrated UI without turning it into a general-purpose BI or notebook environment.
