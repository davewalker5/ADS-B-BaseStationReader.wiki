## Overview

The **Tracker Hub** provides the browser-based **Integrated UI** for ADS-B BaseStation Reader and exposes a **SignalR hub** through which compatible clients can receive live tracked-aircraft updates.

The Integrated UI brings together the main workflows involved in observing, inspecting, enriching, and analysing aircraft received by the tracker.

It currently provides:

- Live aircraft tracking
- Receiver-centred live radar
- Tracking-profile selection and control
- Historical tracking-record search
- Historical aircraft-session details
- Flight-profile and flight-path analysis
- Airport weather lookup
- Airport schedule lookup
- Transient aircraft and flight lookup
- Reference-data import

The UI is hosted directly by the Tracker Hub, so starting the Tracker Hub also starts the browser application.

The SignalR hub is available at:

```text
/hubs/aircraft
````

The Integrated UI complements rather than replaces the other applications and tools in the project.

The Console Tracker, Simulator, Lookup Tool, Flight Recorder, and reporting notebooks remain independently useful.

## Starting the UI and Tracker Hub

Before starting the Tracker Hub, make sure that an ADS-B message source is available and broadcasting BaseStation-format messages on the configured host and port.

From a terminal, change to the Tracker Hub project directory:

```bash
cd BaseStationReader.TrackerHub
```

Then start the application with:

```bash
dotnet run
```

The terminal output shows the address and port on which the application is listening.

For example:

```text
Now listening on: https://0.0.0.0:5001
```

Open a browser and browse to the local machine using the configured port, for example:

```text
https://localhost:5001
```

The Integrated UI opens on the **Live Tracker** page.

Use **Ctrl+C** in the Tracker Hub terminal to stop the application.

## Configuration

Tracker Hub uses the same underlying tracking configuration as the console-based Tracker application.

The environment-appropriate `appsettings` file controls settings including:

- BaseStation message-source host and port
- Receiver latitude and longitude
- HTTP/HTTPS endpoints exposed by Kestrel
- Aircraft lifecycle and removal timeouts
- Tracking profiles
- Tracking behaviour and limits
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

Deployment environments may also override appropriate settings using environment variables.

Before starting the application, make sure that:

1. The configured BaseStation host and port match the ADS-B message source.
2. The configured receiver position is correct for distance and bearing calculations.
3. Kestrel exposes the required application port.
4. Any configured external services have appropriate credentials and endpoint settings.
5. External data is only used in accordance with the provider's current licence and terms.

## Integrated UI Navigation

## Live Tracker

![Live Tracker](https://github.com/davewalker5/ADS-B-BaseStationReader/blob/main/Diagrams/001-live-tracker.png)

The **Live Tracker** is the primary real-time view of aircraft currently maintained by the Tracker Hub.

It reflects the tracker's current in-memory aircraft state rather than historical database records.

The page shows:

- Tracker connection state
- Configured receiver position
- Active tracking profile
- Number of currently tracked aircraft
- Time of the most recent tracker update
- A filterable live-aircraft table
- Current telemetry for each aircraft
- Direct access to transient aircraft and flight lookup

### Tracking Profiles

A tracking profile can be selected from the page before or during an observing workflow.

Profiles can define observation criteria such as:

- Receiver position
- Minimum and maximum altitude
- Maximum tracking distance
- Included aircraft behaviour

Typical uses include focusing on:

- Airport arrivals
- Departures
- Low-level local traffic
- Aircraft within a defined observation radius

The available controls allow the selected profile to be applied and tracking to be started or stopped.

### Live Aircraft Table

Aircraft are identified internally by their ICAO 24-bit address.

The table includes information such as:

| Column    | Description                                 |
| --------- | ------------------------------------------- |
| Callsign  | Current operational callsign when available |
| ICAO      | ICAO 24-bit aircraft address                |
| Status    | Current aircraft lifecycle state            |
| Altitude  | Reported altitude                           |
| V/S       | Vertical rate                               |
| Speed     | Ground speed                                |
| Heading   | Reported track or heading                   |
| Distance  | Distance from the configured receiver       |
| Messages  | Number of messages processed                |
| Last seen | Time of the most recent message             |
| Lookup    | Opens transient aircraft and flight lookup  |

The table can be filtered by callsign or ICAO address.

Aircraft normally retain stable row positions while being updated so that changing telemetry does not cause the live display to jump continuously.

### Transient Lookup from Live Tracking

Selecting **Lookup** for a live aircraft opens the Aircraft and Flight Lookup page with the relevant identifiers pre-populated.

This allows an observer to investigate questions such as:

- Which aircraft is using this ICAO address?
- What is its registration and type?
- Which recognisable flight corresponds to this callsign?
- Which airline operates it?
- What are the origin and destination?

This lookup is interactive and transient.

It is separate from the persistent historical-enrichment workflow.

## Tracking Status

Aircraft move through a defined lifecycle.

| Status       | Meaning                                                               |
| ------------ | --------------------------------------------------------------------- |
| **Active**   | Messages are currently being received                                 |
| **Inactive** | Messages were received recently but are not currently arriving        |
| **Stale**    | No messages have been received for longer and removal is pending      |
| **Locked**   | The persisted tracking record has been closed against further updates |

When an aircraft is removed from the live tracking collection, it is also removed from the Live Tracker and Radar displays.

## Live Radar

![Live Radar](https://github.com/davewalker5/ADS-B-BaseStationReader/blob/main/Diagrams/002-live-radar.png)

The **Radar** page provides a receiver-relative view of aircraft currently being tracked.

It is intended as an observational display for a personally controlled ADS-B receiver.

It is **not** an air-traffic-control system.

The radar displays:

- The configured receiver at the centre
- Compass directions
- Concentric range rings
- Aircraft positioned by range and bearing
- Callsign or ICAO address
- Altitude
- Aircraft orientation where available
- Tracking status
- Recent aircraft trails
- Tracked-aircraft count
- Position-capable-aircraft count
- Active tracking profile
- Current connection state

Only aircraft with sufficient position data can be plotted.

Aircraft without a usable position remain part of the live tracking state but are not placed at an artificial radar location.

### Radar Range

The displayed range can be changed without altering the underlying tracking profile.

Available display ranges may include:

- 10 nautical miles
- 25 nautical miles
- 50 nautical miles
- 100 nautical miles
- 200 nautical miles

The radar range controls only the visual display.

Tracking itself remains governed by the active tracking profile and tracker configuration.

### Aircraft Selection

Selecting an aircraft target displays its current telemetry in the radar detail panel.

This allows the radar to be used as both:

- A spatial overview of local activity
- A way of inspecting an individual live aircraft

### Radar Trails

The radar can retain a recent trail for displayed aircraft.

Trail behaviour is controlled by settings such as:

```text
TrailSeconds
MaximumTrailPoints
MaximumTrailAircraft
```

Old trail points are discarded automatically.

When an aircraft leaves the live tracking collection, its radar target and trail are removed.

## Historical Tracking Database

![Tracking Database](https://github.com/davewalker5/ADS-B-BaseStationReader/blob/main/Diagrams/003-tracking-database.png)

The **Database** area provides read-only access to persisted tracking sessions.

These records represent aircraft observations previously written to the Tracker Hub SQLite database.

Historical records are separate from the current in-memory live aircraft collection.

### Search Filters

Historical observations can be filtered using criteria including:

- Observation date range
- ICAO aircraft address
- Callsign
- Aircraft registration
- Airline name
- Airline IATA or ICAO code
- Flight number
- Tracking status
- Minimum altitude
- Maximum altitude
- Maximum receiver distance
- Presence or absence of position history
- Locked/completed records only

Filters can be combined.

The database remains available for read-only browsing while live tracking and continuous persistence continue.

### Search Results

Search results include summary information such as:

| Column         | Description                                         |
| -------------- | --------------------------------------------------- |
| Record         | Tracking-record identifier                          |
| Aircraft       | Callsign, ICAO address, and registration when known |
| First seen     | Beginning of the observation                        |
| Last seen      | End or latest point of the observation              |
| Duration       | Elapsed observation time                            |
| Altitude range | Minimum and maximum observed altitude               |
| Distance range | Minimum and maximum receiver distance               |
| Positions      | Number of recorded position points                  |
| Status         | Persisted tracking state                            |

Select **View** to open the complete record.

## Historical Aircraft Record

![Aircraft Record](https://github.com/davewalker5/ADS-B-BaseStationReader/blob/main/Diagrams/004-aircraft-record.png)

The historical record page brings together the information captured during one tracked-aircraft observation.

It is the main starting point for reviewing an individual completed or historical tracking session.

Summary information includes:

- Tracking-record identifier
- Callsign
- ICAO aircraft address
- Tracking status
- Session duration
- Message count
- Number of recorded positions
- Altitude range
- Distance range

### Session Information

The session panel includes information such as:

- First seen
- Last seen
- Squawk
- Final speed
- Final heading or track
- Final altitude
- Vertical rate
- Final distance from the receiver

### Aircraft Information

Where locally available aircraft reference data exists, the record may also show:

- Registration
- ICAO address
- Manufacturer
- Aircraft model
- Model ICAO code
- Year manufactured

### Flight Information

Where locally available flight reference data exists, the page may include:

- IATA flight number
- ICAO flight number
- Airline
- Embarkation airport
- Destination airport

Aircraft identification and flight identification are independent.

A historical observation remains useful even when some or all enrichment data is unavailable.

### Position Boundaries

Where position history was recorded, the page shows the first and final stored positions for the observation.

These provide the boundaries of the persisted flight-path data rather than implying that the aircraft was first or last physically present at those exact locations.

### Flight Analysis

Where sufficient position history exists, the historical record provides direct links to:

- **Flight profile**
- **Flight path**

The analysis views therefore form part of the historical-record workflow rather than a separate unrelated reporting area.

### Flight Profile

The **Flight Profile** view presents the aircraft's altitude behaviour through the recorded tracking session.

Typical summary information includes:

- Initial altitude
- Final altitude
- Minimum altitude
- Maximum altitude
- Closest receiver distance
- Furthest receiver distance
- Tracking duration
- Number of recorded positions

Interactive charts include:

- Altitude versus receiver distance
- Altitude versus elapsed observation time

Positions are retained in chronological order.

This means a distance-based chart may move in both directions as an aircraft approaches and then recedes from the receiver.

### Flight Path

![Three-Dimensional Flight Path](https://github.com/davewalker5/ADS-B-BaseStationReader/blob/main/Diagrams/005-3D-flight-ribbon.png)

The **Flight Path** view is opened from the historical aircraft record and provides geographic and three-dimensional representations of the stored position history.

The full analysis may include:

- Two-dimensional geographic flight path
- Interactive three-dimensional flight path
- Start and end markers
- Receiver-relative positioning
- Ground trace
- Altitude representation
- Separate track segments where reception gaps occur
- Position details
- Aircraft and flight context
- Optional geographic ground imagery

The three-dimensional view presents the recorded path as a flight ribbon, allowing altitude change and horizontal movement to be interpreted together.

Interactive controls allow the user to:

- Rotate the scene
- Pan
- Zoom
- Inspect the path from different viewpoints

Depending on the selected analysis options, colouring may represent values such as:

- Altitude
- Elapsed time
- Receiver distance

The Integrated UI incorporates the commonly used analysis previously developed through the project's Jupyter reporting notebooks.

The notebooks remain useful for:

- Experimental analysis
- Custom reporting
- Development of new visualisations
- Standalone exports

#### Optional Mapbox Ground Imagery

Mapbox imagery can optionally provide geographic context beneath flight-path visualisations.

Configure it in the environment-appropriate Tracker Hub settings file:

```json
"Mapbox": {
  "AccessToken": "your-mapbox-access-token",
  "Style": "streets-v12"
}
```

When configured, map imagery is used as supporting geographic context.

If no access token is configured, or if remote imagery cannot be retrieved, the flight-path analysis remains usable without it.

Map imagery is therefore an optional enhancement rather than a requirement for flight-path analysis.

## Airport Weather

The **Weather** page retrieves and decodes aviation weather reports for airports held in the local airport reference database.

The available report types depend on the configured API services.

Supported workflows may include:

- Current weather observations — METAR
- Terminal aerodrome forecasts — TAF

Weather information provides useful observational context but is separate from aircraft tracking itself.

### METAR

![METAR Weather](https://github.com/davewalker5/ADS-B-BaseStationReader/blob/main/Diagrams/006-METAR.png)

A configured METAR-capable service can be selected along with an airport.

The page displays both:

- The raw METAR report
- A decoded human-readable interpretation

Decoded information may include:

- Report type
- Airport
- Observation time
- Wind
- Visibility
- Cloud
- Temperature
- Dew point
- Pressure
- Observation characteristics

The original aviation report remains visible alongside the decoded representation so that the interpretation does not replace the source data.

### TAF

![TAF Weather Forecast](https://github.com/davewalker5/ADS-B-BaseStationReader/blob/main/Diagrams/007-TAF.png)

Where a configured service supports TAF retrieval, the same Weather page can retrieve terminal forecasts.

The page displays:

- Raw TAF
- Decoded report type
- Airport
- Issue time
- Validity period
- Forecast conditions
- Wind
- Cloud
- Temporary conditions
- Becoming conditions

TAF and METAR support is provider-dependent.

Only services with the appropriate configured endpoint are available for the selected report type.

## Airport Schedule

![Airport Schedule](https://github.com/davewalker5/ADS-B-BaseStationReader/blob/main/Diagrams/008-airport-schedule.png)

The **Schedule** page retrieves airport schedule information from a configured schedule service.

Its primary purpose within ADS-B BaseStation Reader is to support local aircraft and flight identification.

A schedule lookup specifies:

- Airport
- API service
- Start date and time
- End date and time

The configured provider may impose its own restrictions on the maximum query interval.

### Schedule Results

Where available, schedule records may include:

- Operational callsign
- IATA flight number
- Airline IATA code
- Airline ICAO code
- Airline name
- Airport IATA code
- Airport ICAO code
- Airport name
- Embarkation airport
- Destination airport
- Arrival or departure direction
- Mapping completeness

The page may distinguish complete and incomplete schedule information, the latter having key schedule properties missing.

## Aircraft and Flight Lookup

![Aircraft and Flight Lookup](https://github.com/davewalker5/ADS-B-BaseStationReader/blob/main/Diagrams/009-aircraft-lookup.png)

The **Lookup** page provides transient aircraft and flight identification.

It can be opened directly or entered from the Live Tracker with the observed aircraft identifiers already populated.

### Aircraft Results

Aircraft lookup may return:

- ICAO aircraft address
- Registration
- Manufacturer
- Aircraft model
- Model IATA code
- Model ICAO code
- Aircraft age or manufacturing information where available

### Flight Results

Flight lookup may return:

- Callsign
- IATA flight number
- ICAO flight number
- Airline IATA code
- Airline ICAO code
- Airline name
- Embarkation
- Destination
- Aircraft identifier
- Model information where available

### Transient External Lookup

The Lookup page is deliberately suitable for one-off investigation.

API-returned business data is treated as transient and is not persisted to the local database.

This keeps a clear distinction between:

- Direct ADS-B observation
- Locally curated reference data
- Transient external enrichment

## Import Reference Data

![Import Reference Data](https://github.com/davewalker5/ADS-B-BaseStationReader/blob/main/Diagrams/010-import-reference-data.png)

The **Import** page loads locally managed aviation reference data into the tracker database from CSV files.

Supported datasets include:

- Aircraft
- Airlines
- Airports
- Flight mappings
- Manufacturers
- Aircraft models

The page presents each reference-data type as a separate import workflow.

### Local Reference Data

Reference data supports human-readable identification of observations.

Examples include mapping ICAO aircraft addresses to manufacturer, model and registration details and mapping flight callsigns to IATA flight numbers, origin, destination and airline.

ADS-B BaseStation Reader prefers this local knowledge and uses it exclusively, with no external API fallback, when resolving historical tracking data to associated aircraft and flight details.

> [!IMPORTANT]
> Do not use data obtained from an external API to populate ADS-B BaseStation Reader's local reference data or caches without first checking the provider's licence and terms of service to ensure that permanent storage, caching, transformation, or reuse of the returned data is permitted.

## SignalR Messaging

The Tracker Hub exposes its live aircraft feed through SignalR at:

```text
/hubs/aircraft
```

Compatible applications can connect independently of the Integrated UI.

The Hub publishes aircraft-state messages including:

| Message           | Data                 | Description                                                    |
| ----------------- | -------------------- | -------------------------------------------------------------- |
| `aircraftUpdate`  | `TrackedAircraftDto` | An aircraft has been added or updated                          |
| `aircraftRemoved` | `TrackedAircraftDto` | An aircraft has been removed from the live tracking collection |

Clients should maintain their own current-aircraft view by:

1. Applying each `aircraftUpdate` to the aircraft identified by its ICAO address.
2. Removing the corresponding aircraft when `aircraftRemoved` is received.

SignalR represents current live state.

Historical tracking records are stored separately in SQLite.

## Connection Recovery

The Integrated UI automatically attempts to recover from temporary interruptions to its live SignalR connection.

While reconnecting:

- The last known aircraft state may remain visible.
- The connection indicator shows that the feed is not currently live.
- Current Hub state is refreshed when the connection is restored.

This avoids leaving the browser indefinitely displaying stale aircraft that may have disappeared while the connection was unavailable.

## Relationship to Other Applications

The Integrated UI and Tracker Hub provide a unified operational interface, but ADS-B BaseStation Reader remains modular.

### Console Tracker

The Console Tracker remains independently usable for:

- Terminal-based monitoring
- Raspberry Pi deployments
- Lightweight tracking
- Minimal-resource environments

It uses the same underlying tracking architecture and configuration concepts.

### Simulator

The Simulator remains a separate BaseStation-format message source.

It can be used in place of live ADS-B traffic for:

- Development
- Testing
- UI validation
- Aircraft lifecycle testing
- Persistence testing

### Flight Recorder

[Flight Recorder](https://github.com/davewalker5/FlightRecorder) remains a separate application for manually curated aircraft sightings.

It can consume live information from the Tracker Hub through SignalR.

Its stored sightings remain separate from Tracker Hub tracking records.

The relationship is therefore:

- Live presentation integration: supported
- Shared tracking database: no
- Automatic sighting synchronisation: no

### Lookup Tool

The standalone Lookup Tool remains useful for command-line or independent lookup workflows.

Equivalent or related lookup capabilities are now increasingly available through the Integrated UI.

### Reporting Notebooks

The reporting notebooks remain available for:

- Experimental analysis
- Custom reporting
- Development of new visualisations
- Standalone exports
- Investigations beyond the scope of the main UI

Mature analysis features can be moved into the Integrated UI without turning it into a general-purpose BI or notebook environment.
