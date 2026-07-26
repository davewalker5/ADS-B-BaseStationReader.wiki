## Overview

The **Tracker Hub** provides the browser-based **Integrated UI** for ADS-B BaseStation Reader and exposes a **SignalR hub** through which compatible clients can receive live tracked-aircraft updates.

The Integrated UI brings together the main workflows involved in observing, inspecting, enriching, and analysing aircraft received by the tracker.

It currently provides:

- Session-based live aircraft observation
- Receiver-centred radar within an active observation session
- Read-only observation-session summaries
- Tracking-profile selection and control
- Observation-session browsing, notes and analysis
- Historical tracking-record search
- Historical aircraft-session details
- Flight-profile and flight-path analysis
- Airport weather lookup
- Airport schedule lookup
- Great-circle airport-route plotting
- Transient aircraft and flight lookup
- Reference-data import and provenance management

The UI is hosted directly by the Tracker Hub, so starting the Tracker Hub also starts the browser application.

The SignalR hub is available at:

```text
/hubs/aircraft
```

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

1. The configured BaseStation host and port match the ADS-B message source
2. The configured receiver position is correct for distance and bearing calculations
3. Kestrel exposes the required application port
4. Any configured external services have appropriate credentials and endpoint settings
5. External data is only used in accordance with the provider's current licence and terms

## Integrated UI Navigation

The primary navigation is arranged around four areas:

1. **Live Tracker** supports session preparation, live aircraft tracking, receiver-centred radar and the current session summary
2. **Lookup** groups Aircraft and Flights, Schedule, Route and Weather into a contextual aviation workspace
3. **Database** opens on Sessions and also provides Tracking Records and historical aircraft analysis
4. **Reference Data** manages locally retained reference data and its provenance

Several pages also provide contextual links that carry the current aircraft, flight, or airport into the next view:

| Starting point         | Link                                 | Destination and result                                                                                         |
| ---------------------- | ------------------------------------ | -------------------------------------------------------------------------------------------------------------- |
| Live Tracker row       | Callsign                             | Opens **Database > Tracking Records** with the callsign filter applied                                         |
| Live Tracker row       | ICAO address                         | Opens **Database > Tracking Records** with the aircraft-address filter applied                                 |
| Live Tracker row       | Distance                             | Opens the **Radar** tab with that aircraft selected                                                             |
| Live Tracker row       | Lookup                               | Opens **Lookup > Aircraft and Flights** with the ICAO address and callsign populated and runs the lookup       |
| Radar aircraft details | Lookup                               | Opens **Lookup > Aircraft and Flights** for the selected radar target                                          |
| Database session       | Records                              | Opens **Database > Tracking Records** filtered to that session, including sessions outside the recent selector |
| Schedule row           | Embarkation or destination IATA code | Opens **Lookup > Weather**, resolves the airport to ICAO, selects METAR, and runs the lookup                    |
| Schedule row           | Route                                | Opens **Lookup > Route** with both endpoints populated and plots the route                                     |

Aircraft and Flights, Schedule, and Weather retain their most recently submitted criteria while the current browser UI session remains active. Returning to one of these tabs restores the criteria and repeats the lookup. This state is held only in the Tracker Hub process for the current UI session; it is not written to browser storage, files, or the database, and is lost when the session ends.

## Live Tracker and Observation Sessions

The **Live Tracker** is organised around an observation session: a single tracking run that groups the aircraft records collected under one set of observing conditions.

The workflow is presented as four tabs:

> Session &rarr; Tracking &harr; Radar &rarr; Summary

Before tracking starts, only **Session** is available. Starting a session enables **Tracking**, **Radar**, and **Summary** and opens Tracking automatically. Radar is unavailable whenever there is no active session. Stopping the session disables Tracking and Radar, closes the session in memory, waits for outstanding tracking data to be persisted, and opens its completed Summary.

Each session stores a historical snapshot of the effective tracking configuration rather than a reference to a profile that could later change. Newly created aircraft tracking records are associated with the active session. Existing records created before observation sessions were introduced remain valid without a session association.

The Tracker connection indicator remains visible throughout the workflow.

### Preparing a Session

![Live Tracker — Session](https://github.com/davewalker5/ADS-B-BaseStationReader/blob/main/Diagrams/001-live-tracker-session.png)

Use the **Session** tab to configure the observation before aircraft tracking begins.

The tab provides:

- Tracking-profile selection
- A preview of the effective profile that will be recorded
- Optional session notes
- The **Start Session** action

The effective-profile preview presents the following values in a compact grid:

- Profile name
- Receiver latitude and longitude
- Receiver elevation
- Minimum and maximum tracked altitude
- Maximum tracking distance
- Included aircraft behaviours

Profiles can therefore focus an observation on conditions such as airport arrivals, departures, low-level local traffic, or aircraft within a defined receiver radius.

If no named profile is selected, the configured default profile name is displayed and recorded. Selecting a profile applies it before the session begins so that the preview represents the actual configuration that will be stored.

Session notes can record free-form context such as the purpose of the observation, weather conditions, or other relevant details. They are optional and are stored with the session.

Select **Start Session** to:

1. Resolve the effective tracking profile.
2. Create and persist a new observation session.
3. Store the effective profile snapshot and optional notes.
4. Begin aircraft tracking.
5. Open the **Tracking** tab.

Once started, the profile and notes become read-only for the lifetime of the session. This preserves an immutable account of the conditions under which its aircraft were observed.

### Tracking Aircraft

![Live Tracker — Tracking](https://github.com/davewalker5/ADS-B-BaseStationReader/blob/main/Diagrams/002-live-tracker-tracking.png)

The **Tracking** tab is the real-time operational view of aircraft currently maintained by the Tracker Hub. It reflects the tracker's current in-memory state rather than historical database records.

The tab shows:

- Active-session status and profile
- Number of currently tracked aircraft
- Active tracking-profile file
- Time of the most recent tracker update
- A filterable live-aircraft table
- Current telemetry for each aircraft
- Direct access to the Radar tab, Tracking Records, and transient aircraft and flight lookup
- The **Stop Session** action

Configuration controls are deliberately absent while tracking. Select **Stop Session** to stop aircraft tracking, clear the active session from memory, flush outstanding persistence operations, and open the **Summary** tab.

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

The callsign, ICAO address, and distance values are also navigation links:

- Select a **callsign** to search the historical Database for that callsign
- Select an **ICAO address** to search the historical Database for that aircraft
- Select a **distance** to open the Radar and select that aircraft

These links make it possible to move directly from the current observation to its spatial or historical context without manually re-entering an identifier.

### Transient Lookup from Live Tracking

Selecting **Lookup** for a live aircraft opens **Lookup > Aircraft and Flights** with the relevant identifiers pre-populated.

This allows an observer to investigate questions such as:

- Which aircraft is using this ICAO address?
- What is its registration and type?
- Which recognisable flight corresponds to this callsign?
- Which airline operates it?
- What are the origin and destination?

This lookup is interactive and transient.

It is separate from the persistent historical-enrichment workflow.

### Session Summary

![Live Tracker — Session Summary](https://github.com/davewalker5/ADS-B-BaseStationReader/blob/main/Diagrams/004-live-tracker-session-summary.png)

The **Summary** tab provides a read-only snapshot of the observation data persisted for the current session.

It is available while a session is active and after it has stopped. During tracking, use **Refresh** to update the snapshot from data persisted so far. After **Stop Session**, the summary is generated automatically once outstanding writes have completed and remains available until a new session starts.

The summary includes:

- **Session** — start time, last recorded activity, observed duration, profile, receiver location, tracking limits, included behaviours, and notes
- **Observation totals** — tracking records, distinct aircraft, distinct callsigns, aircraft with positions, and stored position records
- **Identification** — aircraft identified from local reference data, flights resolved, unidentified aircraft, and resolution percentages
- **Session highlights** — lowest and highest observed altitude, furthest observed aircraft, and longest observed aircraft

All summary information is derived from the SQLite database rather than the in-memory live-aircraft collection. The summary is read-only and does not add reporting data or additional persistence to the tracking workflow.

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

![Live Radar](https://github.com/davewalker5/ADS-B-BaseStationReader/blob/main/Diagrams/003-live-radar.png)

The **Radar** tab within Live Tracker provides a receiver-relative view of aircraft currently being tracked. It is enabled only during an active observation session and shares the Live Tracker connection and live-aircraft state. It is intended as an observational display for a personally controlled ADS-B receiver. It is **not** an air-traffic-control system!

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

Selecting a distance in the Tracking table opens the Radar tab with the corresponding aircraft already selected. The aircraft detail panel also provides a **Lookup** action that carries the selected target's ICAO address and callsign into **Lookup > Aircraft and Flights**.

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

## Contextual Lookup

![Aircraft and Flight Lookup](https://github.com/davewalker5/ADS-B-BaseStationReader/blob/main/Diagrams/005-aircraft-lookup.png)

The **Lookup** area groups four related tools into tabs:

- **Aircraft and Flights**
- **Schedule**
- **Route**
- **Weather**

Existing direct addresses for Schedule, Route, and Weather remain supported, while links within the UI use the tabbed Lookup addresses.

### Aircraft and Flights

The **Aircraft and Flights** tab provides transient aircraft and flight identification. It can be opened directly or entered from Live Tracker or Radar with the observed aircraft identifiers already populated.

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

The Aircraft and Flights tab is deliberately suitable for one-off investigation.

API-returned business data is treated as transient and is not persisted to the local database.

Successful responses are cached temporarily in Tracker Hub process memory to reduce repeated external API calls for identical requests. The aircraft and flight lookup cache lasts for one hour. Cache entries are bounded, expire automatically, are not written to files or the database, and are discarded when Tracker Hub exits.

This keeps a clear distinction between:

- Direct ADS-B observation
- Locally curated reference data
- Transient external enrichment

## Historical Tracking Database

![Database Sessions](https://github.com/davewalker5/ADS-B-BaseStationReader/blob/main/Diagrams/010-database-session.png)

The **Database** area provides read-only access to persisted observation sessions and their aircraft tracking records. It opens on the **Sessions** tab and also includes **Tracking Records**.

These views represent observations previously written to the Tracker Hub SQLite database and remain separate from the current in-memory live aircraft collection.

### Sessions

The Sessions tab presents the context recorded for each observation run. Its filters include:

- A selector containing sessions started within the configured recent-history period, seven days by default
- An unrestricted **From start date**
- An unrestricted **To start date**

The date filters apply to the session start date and are not limited by the recent-session selector. This allows older sessions to be found without first appearing in the dropdown.

The results include every persisted session field except its internal identifier:

- Start date and time
- Tracking profile
- Receiver latitude, longitude and elevation
- Minimum and maximum altitude limits
- Maximum distance
- Included behaviours
- Session notes

Notes are opened from the notebook action in a modal popup rather than being placed inline in the table.

The chart action opens a modal containing the same persisted analysis used by the Live Tracker Summary tab:

- Session context
- Observation totals
- Identification coverage
- Session highlights

Select **Records** to open Tracking Records filtered to that session. The link passes the session directly, so it also works for a session older than the recent-history dropdown. In that case, Tracking Records shows a temporary **Selected session (outside recent list)** option.

### Tracking Records

![Database Tracking Records](https://github.com/davewalker5/ADS-B-BaseStationReader/blob/main/Diagrams/011-database-tracking.png)

Tracking Records searches the aircraft observations associated with sessions. Links from Live Tracker callsigns and ICAO addresses continue to open this tab with the appropriate filter applied.

#### Search Filters

Historical observations can be filtered using criteria including:

- Observation session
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

The **Session** selector identifies recent observation sessions by profile name and local start time. Its history window is controlled by the Tracker Hub database-browser configuration and defaults to seven days. Selecting a session restricts the results to aircraft tracking records associated with that observing run. A direct Records link from the Sessions tab can also select an older session.

The database remains available for read-only browsing while live tracking and continuous persistence continue.

#### Search Results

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

![Aircraft Record](https://github.com/davewalker5/ADS-B-BaseStationReader/blob/main/Diagrams/012-aircraft-record.png)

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

![Three-Dimensional Flight Path](https://github.com/davewalker5/ADS-B-BaseStationReader/blob/main/Diagrams/013-3D-flight-ribbon.png)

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

## Airport Schedule

![Airport Schedule](https://github.com/davewalker5/ADS-B-BaseStationReader/blob/main/Diagrams/006-airport-schedule.png)

The **Schedule** tab in Lookup retrieves transient airport schedule information from a configured schedule service.

Its primary purpose within ADS-B BaseStation Reader is to support local aircraft and flight identification.

API-returned business data is treated as transient and is not persisted to the local database.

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

### Schedule Links

Where a schedule row contains usable airport codes:

- Select the embarkation or destination **IATA code** to open the Weather tab. The airport is resolved through the local airport database, current weather (METAR) is selected, and the lookup runs automatically.
- Select **Route** to open the Route tab with the embarkation and destination populated and the route plotted automatically.

The Route link is unavailable when either endpoint is not a valid three-letter IATA code or when both endpoints are the same.

Successful schedule responses are cached in Tracker Hub process memory for 15 minutes. The cache is transient and does not change the rules governing whether provider data may be stored or reused.

## Route Map

![Route Map](https://github.com/davewalker5/ADS-B-BaseStationReader/blob/main/Diagrams/007-route-map.png)

The **Route** tab in Lookup plots the direct great-circle route between two airports on a Mercator world map.

Enter the three-letter IATA codes for the origin and destination airports and select **Plot**. Airport codes are validated against the local airport reference database, so both airports must have usable coordinates in the imported reference data.

The result includes:

- Origin and destination IATA codes and airport names
- Origin and destination coordinates
- Great-circle distance in nautical miles
- A curved route line sampled along the great-circle path
- Endpoint markers and labels
- A world map fitted to show the complete route

The route follows the shortest path over the Earth's surface. Its curved appearance is a consequence of displaying a great-circle route on a Mercator projection; it is not intended to reproduce an airline's filed or operational flight path.

The Route tab can be opened directly for an ad hoc comparison or from a Schedule result. When opened from Schedule, the embarkation and destination codes are populated and plotted automatically.

## Airport Weather

The **Weather** tab in Lookup retrieves and decodes aviation weather reports for airports held in the local airport reference database.

The available report types depend on the configured API services.

Supported workflows may include:

- Current weather observations — METAR
- Terminal aerodrome forecasts — TAF

Weather information provides useful observational context but is separate from aircraft tracking itself.

### METAR

![METAR Weather](https://github.com/davewalker5/ADS-B-BaseStationReader/blob/main/Diagrams/008-METAR.png)

A configured METAR-capable service can be selected along with an airport.

The page displays both:

- The raw METAR report
- A decoded human-readable interpretation

API-returned business data is treated as transient and is not persisted to the local database.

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

![TAF Weather Forecast](https://github.com/davewalker5/ADS-B-BaseStationReader/blob/main/Diagrams/009-TAF.png)

Where a configured service supports TAF retrieval, the same Weather tab can retrieve terminal forecasts.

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

When Weather is opened from an airport link in a Schedule row, the linked IATA code is resolved through the local airport database. The tab then selects METAR mode, chooses an available METAR-capable service, and retrieves the current report automatically. If the airport is missing, has no valid ICAO code, or no METAR service is configured, it displays an explanatory error.

Successful weather responses are cached in Tracker Hub process memory for five minutes. Cached reports expire automatically and are never written to files or the database.

## Reference Data

![Import Reference Data](https://github.com/davewalker5/ADS-B-BaseStationReader/blob/main/Diagrams/014-reference-data-import.png)

The **Reference Data** area contains **Import** and **Provenance** tabs. Import loads locally managed aviation reference data into the tracker database from CSV files.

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

Examples include:

- Mapping ICAO 24-bit aircraft addresses to registration, manufacturer and model information
- Mapping operational callsigns to recognisable flight numbers
- Associating flights with airlines, origin airports and destinations
- Resolving aircraft models and manufacturers from local reference tables

ADS-B BaseStation Reader prefers this local knowledge and uses it exclusively, with no external API fallback, when resolving historical tracking data to associated aircraft and flight details.

Reference data is deliberately treated as distinct from directly observed ADS-B data.

### Importing Licensed Data

Only data that may legitimately be stored and reused should be imported.

Before importing a dataset, check any applicable:

- Licence
- Terms of service
- Copyright conditions
- Attribution requirements
- Restrictions on storage, caching, transformation or reuse

The fact that data is publicly accessible, downloadable, or available through an API does not necessarily mean that it may be persisted in the local reference database.

The Import tab therefore requires imported data to be associated with an explicit provenance record.

## Reference Data Provenance

![Reference Data Provenance](https://github.com/davewalker5/ADS-B-BaseStationReader/blob/main/Diagrams/015-reference-data-provenance.png)

The **Provenance** tab records where imported reference data came from and the licence under which it is being used.

Provenance is a first-class part of the reference-data model rather than informal documentation maintained separately from the imported records.

A provenance record contains:

| Field                | Purpose                                                                                                              |
| -------------------- | -------------------------------------------------------------------------------------------------------------------- |
| **Source Reference** | A short local identifier used by import files to refer to the provenance record                                      |
| **Source**           | Human-readable name of the organisation, publication, repository, or other source                                    |
| **Source URL**       | URL identifying the source where appropriate                                                                         |
| **Dataset**          | The specific dataset, file, feed, query, or publication from which the data was obtained                             |
| **Version**          | Version, revision, snapshot date, extraction date, commit hash, or other identifier describing the exact source used |
| **Licence**          | The licence or legal basis under which the data is being stored and reused                                           |

Examples might include:

- An FAA publication and its document revision
- A Wikidata SPARQL extraction and extraction date
- A GitHub-hosted dataset and commit hash
- A locally curated dataset
- A public-domain or openly licensed aviation reference source

### Import Workflow

Before importing reference data:

1. Open the **Provenance** tab.
2. Create a provenance record describing the source dataset.
3. Give the record a unique **Source Reference**.
4. Add that Source Reference to each applicable row in the CSV import file.
5. Return to the **Import** tab and import the dataset.

Each imported row must reference an appropriate provenance record using its `Source Reference`.

This creates an explicit relationship between the stored reference data and the source from which it was derived.

A single provenance record may be shared by many imported rows when they originate from the same dataset and version.

Different datasets, versions, extracts, or licences should normally use separate provenance records where doing so is necessary to preserve an accurate audit trail.

### Why Provenance Is Stored

Recording provenance alongside imported data makes it possible to determine later:

- Where a reference value came from
- Which dataset or publication supplied it
- Which version or extraction was used
- Which licence applies to it
- Whether records from a particular source can be identified and reviewed

This is especially important because reference data may come from several different sources with different legal and licensing conditions.

Provenance therefore supports both data quality and responsible reuse.

> [!IMPORTANT]
> Do not import data obtained from an external API, website, publication, repository, or other source unless its licence and terms permit the intended storage and reuse.
>
> Where a source permits transient lookup but not permanent retention, use the **Aircraft and Flight Lookup** workflow rather than importing the returned data into the local reference database.

### Prefer Data That Can Be Retained Indefinitely

For persistent enrichment data, avoid sources whose terms make continued storage dependent on an active subscription or impose a limited retention period, such as requiring cached data to be deleted after a fixed number of days.

ADS-B BaseStation Reader may use enrichment data to identify aircraft and flights and to support permanent historical `SIGHTING` records. If the underlying enrichment data later has to be deleted, those historical records may lose part of the reference data on which their identification depends and may require related data to be removed or reconsidered.

For this reason, persistent imports should preferably use sources whose licence or terms explicitly permit indefinite local retention and reuse.

Sources with temporary caching or subscription-dependent retention may still be suitable for transient lookup, provided their terms permit that use, but should generally not be used to populate the persistent reference-data model.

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
