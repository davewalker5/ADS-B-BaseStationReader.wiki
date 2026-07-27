## Overview

The **Tracker Hub** hosts the browser-based **Integrated UI** for ADS-B BaseStation Reader and exposes a **SignalR hub** through which compatible clients can receive live tracked-aircraft updates.

The Integrated UI brings together the main workflows involved in observing, inspecting, enriching, and analysing aircraft received by the tracker. Its primary navigation follows four areas:

1. **Live Tracker** — prepare and run an observation session, monitor aircraft, use receiver-centred radar, and review the current session
2. **Lookup** — investigate aircraft and flights, airport schedules, routes, and aviation weather
3. **Database** — browse previous observation sessions and search their tracking records
4. **Reference Data** — import locally retained reference data, record its provenance, and maintain aircraft records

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

| Area               | Tabs                                           |
| ------------------ | ---------------------------------------------- |
| **Live Tracker**   | Session, Tracking, Radar, Summary              |
| **Lookup**         | Aircraft and Flights, Schedule, Route, Weather |
| **Database**       | Sessions, Tracking Records, Session Editor     |
| **Reference Data** | Import, Provenance, Aircraft                   |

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

---

## Live Tracker

The **Live Tracker** is organised around an observation session: a single tracking run that groups the aircraft records collected under one set of observing conditions.

The tabs follow the observation workflow:

> Session &rarr; Tracking &harr; Radar &rarr; Summary

Before tracking starts, only **Session** is available. Starting a session enables **Tracking**, **Radar**, and **Summary**, then opens Tracking automatically. Radar is unavailable whenever there is no active session.

Stopping a session disables Tracking and Radar, closes the session in memory, waits for outstanding tracking data to be persisted, and opens its completed Summary.

Each session stores a historical snapshot of the effective tracking configuration rather than a reference to a profile that could later change. New aircraft tracking records are associated with the active session. Records created before observation sessions were introduced remain valid without a session association.

The Tracker connection indicator remains visible throughout the workflow.

### Session

![Live Tracker — Session](https://github.com/davewalker5/ADS-B-BaseStationReader/blob/main/Diagrams/0100-live-tracker-session.png)

Use the **Session** tab to configure an observation before aircraft tracking begins.

The tab provides:

- Tracking-profile selection
- Receiver host and port
- A preview of the effective profile that will be recorded
- Optional session notes
- The **Start Session** action

The effective-profile preview shows:

- Profile name
- Receiver latitude and longitude
- Receiver elevation
- Minimum and maximum tracked altitude
- Maximum tracking distance
- Included aircraft behaviours

Profiles can focus an observation on conditions such as airport arrivals, departures, low-level local traffic, or aircraft within a defined receiver radius.

If no named profile is selected, the configured default profile name is displayed and recorded. Selecting a profile applies it before the session begins, so the preview represents the configuration that will be stored.

The receiver host and port initially default to the BaseStation message-source values read from the applicable `appsettings` file. After a session is started, those values become the defaults for the next session and remain the last-used values until Tracker Hub is restarted. The host and port selected when the session starts are stored with the session.

Session notes can record free-form context such as the purpose of the observation, weather conditions, or other relevant details.

Select **Start Session** to:

1. Resolve the effective tracking profile.
2. Connect to the configured receiver host and port.
3. Create and persist a new observation session.
4. Store the receiver details, effective profile snapshot, and optional notes.
5. Begin aircraft tracking.
6. Open the **Tracking** tab.

Once started, the profile and notes remain read-only for the lifetime of the session. This preserves an immutable account of the conditions under which its aircraft were observed.

### Tracking

![Live Tracker — Tracking](https://github.com/davewalker5/ADS-B-BaseStationReader/blob/main/Diagrams/0200-live-tracker-tracking.png)

The **Tracking** tab is the real-time operational view of aircraft currently maintained by the Tracker Hub. It reflects the tracker's current in-memory state rather than historical database records.

It shows:

- Active-session status and profile
- Number of currently tracked aircraft
- Active tracking-profile file
- Time of the most recent tracker update
- A filterable live-aircraft table
- Current telemetry for each aircraft
- Links to Radar, historical Tracking Records, and transient lookup
- The **Stop Session** action

Configuration controls are deliberately unavailable while tracking.

Select **Stop Session** to stop tracking, clear the active session from memory, flush outstanding persistence operations, and open the **Summary** tab.

#### Live Aircraft Table

Aircraft are identified internally by their ICAO 24-bit address.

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

The table can be filtered by callsign or ICAO address. Aircraft normally retain stable row positions while being updated so that changing telemetry does not cause the display to jump continuously.

The callsign, ICAO address, and distance values are navigation links:

- Select a **callsign** to search historical Tracking Records for that callsign.
- Select an **ICAO address** to search historical Tracking Records for that aircraft.
- Select a **distance** to open Radar with that aircraft selected.

Selecting **Lookup** opens **Lookup > Aircraft and Flights** with the aircraft identifiers populated. The lookup is interactive and transient, and remains separate from persistent historical enrichment.

#### Tracking Status

Aircraft move through a defined lifecycle:

| Status       | Meaning                                                               |
| ------------ | --------------------------------------------------------------------- |
| **Active**   | Messages are currently being received                                 |
| **Inactive** | Messages were received recently but are not currently arriving        |
| **Stale**    | No messages have been received for longer and removal is pending      |
| **Locked**   | The persisted tracking record has been closed against further updates |

When an aircraft is removed from the live tracking collection, it is also removed from the Tracking and Radar displays.

### Radar

![Live Radar](https://github.com/davewalker5/ADS-B-BaseStationReader/blob/main/Diagrams/0300-live-radar.png)

The **Radar** tab provides a receiver-relative view of aircraft currently being tracked. It is enabled only during an active observation session and shares the Live Tracker connection and live-aircraft state.

It is intended as an observational display for a personally controlled ADS-B receiver. It is **not** an air-traffic-control system.

The radar displays:

- The configured receiver at the centre
- Compass directions and concentric range rings
- Aircraft positioned by range and bearing
- Callsign or ICAO address
- Altitude and aircraft orientation where available
- Tracking status and recent trails
- Tracked-aircraft and position-capable-aircraft counts
- Active tracking profile
- Current connection state

Only aircraft with sufficient position data can be plotted. Aircraft without a usable position remain part of the live tracking state but are not placed at an artificial location.

#### Radar Range

The displayed range can be changed without altering the active tracking profile. Available display ranges may include 10, 25, 50, 100, and 200 nautical miles.

The range controls only the display. Tracking remains governed by the active profile and tracker configuration.

#### Aircraft Selection

Selecting a target displays its current telemetry in the radar detail panel.

Selecting a distance in the Tracking table opens Radar with the corresponding aircraft selected. The detail panel also provides a **Lookup** action that carries the selected ICAO address and callsign into **Lookup > Aircraft and Flights**.

#### Radar Trails

Radar can retain a recent trail for displayed aircraft. Trail behaviour is controlled by settings such as:

```text
TrailSeconds
MaximumTrailPoints
MaximumTrailAircraft
```

Old trail points are discarded automatically. When an aircraft leaves the live tracking collection, its target and trail are removed.

### Summary

![Live Tracker — Session Summary](https://github.com/davewalker5/ADS-B-BaseStationReader/blob/main/Diagrams/0400-live-tracker-session-summary.png)

The **Summary** tab provides a read-only snapshot of observation data persisted for the current session.

It is available while a session is active and after it has stopped. During tracking, select **Refresh** to update the snapshot from data persisted so far. After **Stop Session**, the summary is generated automatically once outstanding writes have completed and remains available until a new session starts.

The summary includes:

- **Session** — start time, last recorded activity, observed duration, profile, receiver location, tracking limits, included behaviours, and notes
- **Observation totals** — tracking records, distinct aircraft, distinct callsigns, aircraft with positions, and stored position records
- **Identification** — aircraft identified from local reference data, flights resolved, unidentified aircraft, and resolution percentages
- **Session highlights** — lowest and highest observed altitude, furthest observed aircraft, and longest observed aircraft

All summary information is derived from SQLite rather than the in-memory live-aircraft collection. The summary is read-only and does not add reporting data or additional persistence to the tracking workflow.

---

## Lookup

![Aircraft and Flight Lookup](https://github.com/davewalker5/ADS-B-BaseStationReader/blob/main/Diagrams/0500-aircraft-lookup.png)

The **Lookup** area groups four related contextual aviation tools:

- **Aircraft and Flights**
- **Schedule**
- **Route**
- **Weather**

Existing direct addresses for Schedule, Route, and Weather remain supported, while links within the UI use the tabbed Lookup addresses.

### Aircraft and Flights

The **Aircraft and Flights** tab provides transient aircraft and flight identification. It can be opened directly or from Tracking or Radar with the observed aircraft identifiers already populated.

Aircraft results may include:

- ICAO aircraft address
- Registration
- Manufacturer and model
- Model IATA and ICAO codes
- Aircraft age or manufacturing information where available

Flight results may include:

- Callsign
- IATA and ICAO flight numbers
- Airline IATA and ICAO codes
- Airline name
- Embarkation and destination
- Aircraft identifier and model information where available

Locally stored reference data is resolved first. A transient external API lookup can be used where local information is unavailable and a matching service is configured.

API-returned business data is not persisted to the local database. Successful responses are cached in Tracker Hub process memory for one hour to reduce repeated requests. Cache entries are bounded, expire automatically, and are discarded when Tracker Hub exits.

This maintains a distinction between:

- Direct ADS-B observation
- Locally curated reference data
- Transient external enrichment

### Schedule

![Airport Schedule](https://github.com/davewalker5/ADS-B-BaseStationReader/blob/main/Diagrams/0600-airport-schedule.png)

The **Schedule** tab retrieves transient airport schedule information from a configured service. Its main purpose is to support local aircraft and flight identification.

A lookup specifies:

- Airport
- API service
- Start date and time
- End date and time

The provider may restrict the maximum query interval.

Results may include the operational callsign, flight number, airline, airport identifiers, embarkation, destination, arrival or departure direction, and mapping completeness.

Where a row contains usable airport codes:

- Select an embarkation or destination **IATA code** to open Weather. The airport is resolved through local reference data, METAR is selected, and the lookup runs automatically.
- Select **Route** to open the Route tab with both endpoints populated and plotted.

Route is unavailable when either endpoint is not a valid three-letter IATA code or when the endpoints are the same.

Schedule data is transient and is not persisted. Successful responses are cached in Tracker Hub process memory for 15 minutes.

### Route

![Route Map](https://github.com/davewalker5/ADS-B-BaseStationReader/blob/main/Diagrams/0700-route-map.png)

The **Route** tab plots the direct great-circle route between two airports on a Mercator world map.

Enter the three-letter IATA codes for the origin and destination and select **Plot**. Both airports must exist in local reference data and have usable coordinates.

The result includes:

- Origin and destination codes, names, and coordinates
- Great-circle distance in nautical miles
- A sampled great-circle route line
- Endpoint markers and labels
- A world map fitted to the complete route

The route follows the shortest path over the Earth's surface. Its curved appearance results from displaying a great-circle route on a Mercator projection; it does not represent an airline's filed or operational flight path.

Route can be used directly or opened from a Schedule result with the endpoints populated and plotted automatically.

### Weather

The **Weather** tab retrieves and decodes aviation weather reports for airports held in local reference data. Available report types depend on the configured services and may include current observations (METAR) and terminal forecasts (TAF).

Weather provides observational context but remains separate from aircraft tracking.

#### METAR

![METAR Weather](https://github.com/davewalker5/ADS-B-BaseStationReader/blob/main/Diagrams/0800-METAR.png)

The page displays the raw METAR together with a decoded interpretation. Decoded information may include the airport, observation time, wind, visibility, cloud, temperature, dew point, pressure, and observation characteristics.

The original report remains visible so that the interpretation does not replace its source.

#### TAF

![TAF Weather Forecast](https://github.com/davewalker5/ADS-B-BaseStationReader/blob/main/Diagrams/0900-TAF.png)

Where a configured service supports TAF, the page displays the raw forecast together with decoded issue time, validity period, forecast conditions, wind, cloud, and temporary or becoming conditions.

Only services with the appropriate endpoint are available for the selected report type.

When Weather is opened from a Schedule row, the linked IATA code is resolved through local reference data. The tab selects METAR, chooses an available service, and retrieves the current report. An explanatory error is displayed if the airport cannot be resolved, has no valid ICAO code, or no METAR service is configured.

Weather data is transient and is not persisted. Successful responses are cached in Tracker Hub process memory for five minutes.

---

## Database

![Database Sessions](https://github.com/davewalker5/ADS-B-BaseStationReader/blob/main/Diagrams/1000-database-session.png)

The **Database** area provides access to persisted observation sessions and aircraft tracking records. It opens on **Sessions** and also contains **Tracking Records** and **Session Editor**.

These views represent observations written to the Tracker Hub SQLite database and remain separate from the current in-memory aircraft collection. Historical sessions can be edited or deleted only while no observation session is active.

### Sessions

The **Sessions** tab presents the context recorded for each observation run.

Its filters include:

- A selector containing sessions started within the configured recent-history period, seven days by default
- An unrestricted **From start date**
- An unrestricted **To start date**

Date filters apply to the session start date and are not limited by the recent-session selector. Older sessions can therefore be found without first appearing in the dropdown.

Results show the persisted session data other than internal identifiers:

- Start date and time
- Tracking profile
- Receiver host and port
- Receiver latitude, longitude, and elevation
- Minimum and maximum altitude limits
- Maximum distance
- Included behaviours
- Session notes

The notebook action opens notes in a modal. The chart action opens the same persisted analysis used by Live Tracker Summary: session context, observation totals, identification coverage, and session highlights.

When no session is active, the **Edit** action appears immediately after the analysis action. Select it to open **Database > Session Editor** with that session loaded.

The **Delete** action appears immediately after Edit. Select it to open a confirmation dialog describing the permanent deletion. Confirming removes the session, all of its tracked-aircraft records, and their stored positions. Cancelling leaves the session unchanged.

The Edit and Delete actions are unavailable while an observation session is active.

Select **Records** to open Tracking Records filtered to that session. This also works for a session outside the recent-history dropdown; Tracking Records then shows a temporary **Selected session (outside recent list)** option.

### Session Editor

![Database Session Editor](https://github.com/davewalker5/ADS-B-BaseStationReader/blob/main/Diagrams/1150-database-session-editor.png)

The **Session Editor** tab updates the notes stored with a completed observation session. It is laid out like **Live Tracker > Session**, showing the recorded receiver and tracking-profile context alongside the editable notes.

The editor displays:

- Tracking profile
- Receiver host and port
- The recorded tracking-profile snapshot, including receiver position, tracking limits, and included behaviours
- Session start time
- Editable session notes
- The **Save session** action
- The **Delete session** action

Only the notes can be changed. The receiver host and port, tracking profile, profile snapshot, and other recorded parameters are fixed because they relate to the tracking profile and receiver connection used in the session.

To edit a session:

1. Make sure that no observation session is active.
2. Open **Database > Sessions** and find the required session.
3. Select its **Edit** action.
4. Update the notes in **Session Editor**.
5. Select **Save session** to persist the changes.

To delete the loaded session, select **Delete session** and review the confirmation dialog. Confirming deletes the session, its tracked-aircraft records, and all positions stored for those records. Cancelling closes the dialog without changing the database.

The **Session Editor** tab and the per-session Edit and Delete actions are unavailable while any observation session is active. This prevents historical sessions from being changed or removed during live tracking.

### Tracking Records

![Database Tracking Records](https://github.com/davewalker5/ADS-B-BaseStationReader/blob/main/Diagrams/1100-database-tracking.png)

The **Tracking Records** tab searches aircraft observations associated with sessions. Links from Live Tracker callsigns and ICAO addresses open this tab with the corresponding filter applied.

Filters include:

- Observation session and date range
- ICAO aircraft address and callsign
- Aircraft registration
- Airline name, IATA code, or ICAO code
- Flight number
- Tracking status
- Minimum and maximum altitude
- Maximum receiver distance
- Presence or absence of position history
- Locked or completed records only

Filters can be combined.

The Session selector identifies recent observations by profile name and local start time. Its history window is controlled by the database-browser configuration and defaults to seven days. A Records link from Sessions can also select an older session directly.

Search results summarise:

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

Select **View** to open the complete historical record.

The database remains available for read-only browsing while live tracking and continuous persistence continue.

### Historical Aircraft Record

![Aircraft Record](https://github.com/davewalker5/ADS-B-BaseStationReader/blob/main/Diagrams/1200-aircraft-record.png)

The historical record combines the information captured during one tracked-aircraft observation.

It may include:

- Callsign, ICAO address, status, duration, and message count
- Position count, altitude range, and distance range
- First and last seen times
- Squawk and final telemetry
- Locally resolved aircraft, manufacturer, and model information
- Locally resolved flight, airline, embarkation, and destination information
- First and final stored positions

Aircraft and flight identification are independent. A historical observation remains useful even when some enrichment data is unavailable.

First and final stored positions are the boundaries of the persisted position history; they do not imply that the aircraft was physically first or last present at those exact locations.

Where sufficient position history exists, the record links to **Flight Profile** and **Flight Path**.

#### Flight Profile

Flight Profile presents altitude behaviour through the recorded observation.

Summary information includes initial, final, minimum, and maximum altitude; closest and furthest receiver distance; duration; and recorded-position count.

Interactive charts show:

- Altitude versus receiver distance
- Altitude versus elapsed observation time

Positions remain in chronological order, so a distance-based chart may move in both directions as an aircraft approaches and then recedes.

#### Flight Path

![Three-Dimensional Flight Path](https://github.com/davewalker5/ADS-B-BaseStationReader/blob/main/Diagrams/1300-3D-flight-ribbon.png)

Flight Path provides geographic and three-dimensional representations of stored position history.

It may include:

- Two-dimensional geographic and interactive three-dimensional paths
- Start and end markers
- Receiver-relative positioning and a ground trace
- Altitude representation
- Separate segments where reception gaps occur
- Position, aircraft, and flight context
- Optional geographic ground imagery

The three-dimensional flight ribbon allows altitude change and horizontal movement to be interpreted together. The scene can be rotated, panned, zoomed, and inspected from different viewpoints. Colouring can represent values such as altitude, elapsed time, or receiver distance.

The Integrated UI incorporates commonly used analysis previously developed in the project's reporting notebooks. The notebooks remain useful for experimental analysis, custom reporting, new visualisations, and standalone exports.

##### Optional Mapbox Ground Imagery

Mapbox imagery can provide geographic context beneath flight-path visualisations:

```json
"Mapbox": {
  "AccessToken": "your-mapbox-access-token",
  "Style": "streets-v12"
}
```

If no access token is configured, or remote imagery cannot be retrieved, flight-path analysis remains usable without it.

---

## Reference Data

![Import Reference Data](https://github.com/davewalker5/ADS-B-BaseStationReader/blob/main/Diagrams/1400-reference-data-import.png)

The **Reference Data** area contains **Import**, **Provenance**, and **Aircraft** tabs.

Reference data supports human-readable identification of observations, including:

- Mapping ICAO aircraft addresses to registrations, manufacturers, and models
- Mapping operational callsigns to recognisable flights
- Associating flights with airlines, origins, and destinations
- Resolving aircraft models and manufacturers

ADS-B BaseStation Reader uses local reference data exclusively, with no external API fallback, when resolving historical records. Reference data is therefore distinct from both directly observed ADS-B data and transient external lookup results.

### Import

The **Import** tab loads locally managed CSV reference data into the tracker database.

Supported datasets include:

- Aircraft
- Airlines
- Airports
- Flight mappings
- Manufacturers
- Aircraft models

Only data that may legitimately be stored and reused should be imported. Before importing, check the applicable licence, terms, copyright, attribution requirements, and any restrictions on storage, caching, transformation, or reuse.

Public availability does not necessarily imply permission for permanent storage. Every imported row must therefore be associated with an explicit provenance record.

### Provenance

![Reference Data Provenance](https://github.com/davewalker5/ADS-B-BaseStationReader/blob/main/Diagrams/1500-reference-data-provenance.png)

The **Provenance** tab records where imported data came from and the licence under which it is used.

| Field                | Purpose                                                                 |
| -------------------- | ----------------------------------------------------------------------- |
| **Source Reference** | Short local identifier used by import files                             |
| **Source**           | Organisation, publication, repository, or other source                  |
| **Source URL**       | URL identifying the source where appropriate                            |
| **Dataset**          | Specific dataset, file, feed, query, or publication                     |
| **Version**          | Revision, snapshot date, extraction date, commit, or similar identifier |
| **Licence**          | Licence or legal basis permitting storage and reuse                     |

A provenance record might describe an FAA publication and revision, a Wikidata extraction and date, a GitHub-hosted dataset and commit, or a locally curated dataset.

#### Import Workflow

1. Open **Reference Data > Provenance**.
2. Create a record describing the source dataset.
3. Give it a unique **Source Reference**.
4. Add that Source Reference to each applicable CSV row.
5. Open **Reference Data > Import** and import the dataset.

A provenance record may be shared by rows originating from the same dataset and version. Different datasets, versions, extracts, or licences should use separate records where necessary to preserve an accurate audit trail.

Recording provenance makes it possible to determine where a value came from, which dataset and version supplied it, which licence applies, and which records belong to a particular source.

> [!IMPORTANT]
> Do not import data from an API, website, publication, repository, or other source unless its licence and terms permit the intended storage and reuse.
>
> Where a source permits transient lookup but not permanent retention, use **Lookup > Aircraft and Flights** instead.

For persistent enrichment, prefer sources that explicitly permit indefinite local retention and reuse. Sources with subscription-dependent or limited retention may be suitable for transient lookup, but should generally not populate the persistent reference-data model.

### Aircraft

![Reference Data Aircraft](https://github.com/davewalker5/ADS-B-BaseStationReader/blob/main/Diagrams/1600-reference-aircraft.png)

The **Aircraft** tab searches and maintains the aircraft reference records used to turn received ICAO addresses into recognisable registrations, manufacturers, and models.

Aircraft can be found by:

- **ICAO address**
- **Registration**
- A combination of both values

At least one filter is required. This prevents an unfiltered search from loading the complete aircraft reference table, which may contain hundreds of thousands of records. Search results are shown beneath the filters and include the ICAO address, registration, model, manufacture year, age, provenance reference, and a Delete action.

Select a result row to load it into the aircraft editor. The editor contains:

| Field            | Purpose                                                                                      |
| ---------------- | -------------------------------------------------------------------------------------------- |
| **ICAO address** | The aircraft's unique 24-bit ICAO address                                                    |
| **Registration** | The aircraft registration or tail number                                                     |
| **Manufactured** | The year in which the aircraft was manufactured, where known                                 |
| **Age**          | The recorded aircraft age, where known                                                       |
| **Manufacturer** | Selects the manufacturer and limits the available model choices                              |
| **Model**        | Selects a model belonging to the chosen manufacturer                                         |
| **Provenance**   | Records the source of the aircraft data as `<Source Reference> - <Source>`                    |

Changing the manufacturer clears a model selection that does not belong to the newly selected manufacturer. This prevents an aircraft from being saved with an inconsistent manufacturer and model combination.

The editor remains available when no search result is selected, allowing a new aircraft to be entered manually:

1. Open **Reference Data > Aircraft**.
2. Enter the aircraft properties.
3. Select the manufacturer and then the corresponding model.
4. Select the provenance record describing the source of the information.
5. Select **Save aircraft**.

To update an aircraft, find it using the filters, select its result row, change the required fields, and select **Save aircraft**. The **Clear** action resets the editor and returns it to add mode without changing the database.

To delete an aircraft, select the trash icon in the result row's **Delete** column. Review the confirmation dialog and select **Delete aircraft** to continue, or cancel to leave the record unchanged.

Aircraft can still be searched and reviewed while a live tracking session is active. Editing, saving, and deletion are unavailable until the live session ends, preventing reference records from being changed while they may be in use by tracking.

---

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
