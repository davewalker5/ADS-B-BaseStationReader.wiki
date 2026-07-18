# Integrated UI and SignalR Hub

## Overview

The **Tracker Hub** provides the browser-based **Integrated UI** for the ADS-B tracking application and also exposes a **SignalR hub** that compatible clients can use to receive live tracked-aircraft updates.

The application therefore serves two related purposes:

- It provides a browser-based interface for live tracking, historical tracking data, flight analysis, and live radar.
- It provides a SignalR endpoint through which other applications can consume live aircraft updates.

The Integrated UI complements rather than replaces the other applications in the project. The Simulator, Console Tracker, Lookup Tool, Flight Recorder, and reporting notebooks remain independently usable.

The SignalR hub is available at:

```text
/hubs/aircraft
```

The Integrated UI is hosted by the Tracker Hub itself, so starting the Tracker Hub also starts the browser UI.

## Starting the UI and Tracker Hub

Before starting the Tracker Hub, make sure an ADS-B message source is running and broadcasting BaseStation-format messages on the host and port configured for the application.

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
Now listening on: http://0.0.0.0:8089
```

Open a browser and browse to the local machine using the configured port, for example:

```text
http://localhost:8089
```

The Integrated UI should open with the live tracking page.

Press **Esc** in the Tracker Hub terminal, or use **Ctrl+C**, to stop the application.

## Configuration

Tracker Hub uses the same tracking configuration and command-line options as the console-based Tracker application.

The environment-appropriate _appsettings_ file controls settings including:

- The BaseStation message-source host and port
- The HTTP/HTTPS endpoints exposed by Kestrel
- CORS configuration where required
- Receiver latitude and longitude
- Aircraft status and removal timeouts
- Tracking profiles, behaviours, and limits
- Tracking database configuration
- Continuous database-writing options
- Integrated UI options such as radar settings
- Optional Mapbox configuration for flight-path maps

For local development this will normally be:

```text
BaseStationReader.TrackerHub/appsettings.Development.json
```

Before starting the application, make sure:

1. The configured BaseStation host and port match the ADS-B message source
2. The Kestrel configuration exposes the port on which the UI and SignalR hub should be available
3. Any required CORS settings include clients that need to connect remotely

The Integrated UI does not provide controls for modifying these settings while the application is running.

# Integrated UI

The Integrated UI provides three main areas:

- **Live Tracker** — current aircraft being tracked
- **Radar** — receiver-centred live radar display
- **Database** — historical tracking records and flight analysis

Use the navigation at the top of the application to move between them.

## Live Tracker

![Live Tracker](https://github.com/davewalker5/ADS-B-BaseStationReader/blob/main/Diagrams/live-tracker.png)

The Live Tracker displays aircraft currently held by the Tracker Hub's live tracking state.

It does not use historical database records to determine which aircraft are currently being tracked.

The page shows:

- Tracker Hub connection status.
- Number of aircraft currently being tracked.
- Active tracking profile.
- Time of the most recent update.
- A filterable and sortable aircraft table.
- Aircraft tracking status.
- Details for the selected aircraft.

### Aircraft Table

Aircraft are identified by their ICAO 24-bit address.

The live table includes:

| Column    | Description                                             |
| --------- | ------------------------------------------------------- |
| Callsign  | Current flight callsign, when available                 |
| ICAO      | Aircraft ICAO 24-bit address                            |
| Status    | Current tracking status                                 |
| Altitude  | Reported altitude in feet                               |
| V/S       | Vertical rate in feet per minute                        |
| Speed     | Ground speed in knots                                   |
| Heading   | Reported track or heading in degrees                    |
| Distance  | Distance from the configured receiver in nautical miles |
| Messages  | Number of messages processed for the aircraft           |
| Last seen | Time of the most recent aircraft message                |

Aircraft normally retain the position they were assigned when they entered the live collection. Updating their telemetry does not continuously reorder the table.

Select a sortable column heading to sort by that column. Select it again to reverse the sort direction.

The filter accepts either a callsign or ICAO address.

### Aircraft Details

Select an aircraft row to display its current details, including:

- Tracking status
- Callsign
- ICAO address
- Squawk code
- Classified behaviour
- Altitude
- Vertical rate
- Latitude and longitude
- Ground speed
- Track
- Distance from the receiver

The Live Tracker is read-only.

## Tracking Status

Aircraft are assigned a tracking status based on their current state:

| Status       | Meaning                                                                         |
| ------------ | ------------------------------------------------------------------------------- |
| **Active**   | Messages are currently being received                                           |
| **Inactive** | Messages were received recently but are not currently arriving                  |
| **Stale**    | No messages have been received for a while and the aircraft is awaiting removal |
| **Locked**   | The persisted tracking record has been locked against further updates           |

When an aircraft is removed from the Tracker Hub's live tracking collection, it is also removed from the browser display.

# SignalR Messaging

The Tracker Hub exposes its live aircraft feed through SignalR at:

```text
/hubs/aircraft
```

Compatible applications can connect to this endpoint independently of the Integrated UI.

The Hub publishes two aircraft messages:

| Message         | Data               | Description                                                                                                                                |
| --------------- | ------------------ | ------------------------------------------------------------------------------------------------------------------------------------------ |
| aircraftUpdate  | TrackedAircraftDto | An aircraft has been added or updated. The message contains the latest tracked properties, including tracking state/staleness information. |
| aircraftRemoved | TrackedAircraftDto | The aircraft has been removed from the live tracking collection and is no longer being tracked.                                            |

Clients should maintain their own view of current aircraft by:

1. Applying each _aircraftUpdate_ to the aircraft identified by its ICAO address
2. Removing the corresponding aircraft when _aircraftRemoved_ is received

SignalR is used for current live state. Historical tracking records are stored separately in the Tracker Hub database.

## Connection Recovery

The Integrated UI automatically attempts to recover from temporary interruptions to its live connection.

While reconnecting:

- The last known aircraft state can remain visible
- The connection indicator shows that updates are not currently live
- Current Hub state is refreshed when the connection is restored

This prevents the browser from continuing indefinitely with aircraft that may have disappeared while the connection was unavailable.

# Live Radar

![Live Radar](https://github.com/davewalker5/ADS-B-BaseStationReader/blob/main/Diagrams/live-radar.png)

The **Radar** page provides a receiver-centred view of aircraft currently being tracked.

It is intended as an observational display for a personally controlled ADS-B receiver and is **not an air-traffic-control system**.

The radar displays:

- The configured receiver at the centre
- Concentric range rings
- Compass directions
- Aircraft positioned relative to the receiver
- Callsign, or ICAO address when no callsign is available
- Altitude
- Aircraft track where available
- Tracking status
- Recent aircraft trails
- Details for a selected aircraft
- Current connection state
- Tracked-aircraft and position-capable-aircraft counts
- Active tracking profile

Available display ranges are:

- 10 nautical miles
- 25 nautical miles
- 50 nautical miles
- 100 nautical miles
- 200 nautical miles

Only aircraft with sufficient position information can be plotted.

Aircraft without complete position data remain part of the tracked-aircraft count but are not drawn at an artificial position.

### Radar Trails

The radar can retain a recent trail for each displayed aircraft.

Trail behaviour is controlled by:

- TrailSeconds
- MaximumTrailPoints
- MaximumTrailAircraft

Old trail points are automatically removed.

When an aircraft leaves the live tracking collection, its radar target and trail are removed.

### Radar Configuration

Radar defaults are configured under:

```text
WebUi:Radar
```

in the environment-appropriate Tracker Hub settings file.

The default configuration uses:

- Maximum range: **50 nautical miles**
- Trail age: **120 seconds**
- Maximum trail length: **100 points**
- Maximum aircraft with trails: **250**

The displayed radar range can also be changed temporarily from the Radar page without modifying the saved configuration.

# Historical Tracking Database

![Database Browser](https://github.com/davewalker5/ADS-B-BaseStationReader/blob/main/Diagrams/database-browser.png)

The **Database** area provides read-only access to historical tracking sessions stored by Tracker Hub.

Historical records are separate from the live aircraft collection.

The browser supports filtering by:

- Observation start and end dates
- ICAO aircraft address
- Callsign
- Aircraft registration
- Airline name
- Airline IATA or ICAO code
- IATA or ICAO flight number
- Tracking status
- Minimum and maximum final altitude
- Maximum final distance from the receiver
- Presence or absence of position history
- Locked/completed records only

Filters can be combined.

ICAO matching supports the beginning of an address, while callsign and related lookup fields support partial matching.

The **Locked/completed records only** option is disabled by default because useful tracking sessions may exist with another final persisted status if the Tracker Hub stopped before the record's final status transition was written.

### Pagination

The **Rows per page** selector supports:

- 10
- 25
- 50
- 100

records per page.

## Historical Results

Search results are ordered by most recently seen record.

The results include:

| Column         | Description                                         |
| -------------- | --------------------------------------------------- |
| Record         | Tracking-record identifier                          |
| Aircraft       | Callsign, ICAO address, and registration when known |
| First seen     | Start of the tracking session                       |
| Last seen      | End of the tracking session                         |
| Duration       | Elapsed time between first and last observation     |
| Altitude range | Minimum and maximum recorded altitude               |
| Distance range | Minimum and maximum receiver distance               |
| Positions      | Number of recorded positions                        |
| Status         | Final persisted tracking status                     |

Select **View** to open the complete historical record.

## Historical Record Details

![Aircraft Record](https://github.com/davewalker5/ADS-B-BaseStationReader/blob/main/Diagrams/aircraft-record.png)

The record-detail page includes:

- Session identifier
- Tracking status
- First and last observation times
- Tracking duration
- Message count
- Final telemetry
- Position count
- Altitude and distance ranges
- First and final recorded positions

Where lookup information is available, it can also show:

- Aircraft registration
- Manufacturer
- Aircraft model
- Model ICAO code
- Year manufactured
- Flight number
- Airline
- Embarkation
- Destination

Historical data is read-only through the Integrated UI.

# Flight Analysis

Historical records with suitable position data can be analysed directly from the Integrated UI.

Two views are available:

- **Flight Profile**
- **Flight Path**

## Flight Profile

![Flight Profile](https://github.com/davewalker5/ADS-B-BaseStationReader/blob/main/Diagrams/flight-profile.png)

The Flight Profile page displays the aircraft's altitude during the recorded tracking session.

Summary information includes:

- Initial altitude
- Final altitude
- Minimum altitude
- Maximum altitude
- Closest distance from the receiver
- Furthest distance from the receiver
- Tracking duration
- Number of recorded positions

Two interactive charts are provided:

- **Altitude versus distance from the receiver**
- **Altitude versus elapsed tracking time**

Positions remain in chronological order.

This means the distance chart may move backwards as well as forwards along its horizontal axis as an aircraft approaches and then moves away from the receiver.

Hover over or focus a chart point to inspect information including:

- Position sequence
- Timestamp or receiver distance
- Altitude
- Bearing from the receiver when available
- Latitude and longitude when recorded

Records without enough usable position data display an insufficient-data message rather than an empty chart.

Missing values are not treated as zero.

## Flight Path

![Flight Profile](https://github.com/davewalker5/ADS-B-BaseStationReader/blob/main/Diagrams/3d-flightpath.png)

The Flight Path page provides both geographic and three-dimensional representations of a historical tracking session.

It includes:

- A two-dimensional latitude/longitude flight path
- An interactive three-dimensional flight path incorporating altitude
- Start and end markers
- The configured receiver position
- Details for recorded positions
- Separate path segments where significant reception gaps occurred
- A ground trace beneath the three-dimensional path
- Aircraft, flight, route, and session information
- Colouring by altitude, elapsed time, or receiver distance
- Optional Mapbox ground imagery

Mouse or touch controls can be used to:

- Pan and zoom the geographic view
- Rotate the three-dimensional scene
- Pan and zoom the three-dimensional view

The Integrated UI implements the commonly used analysis previously available through the flight-path reporting notebook.

The notebooks remain available separately for experimental analysis, custom reporting, and standalone exports.

## Optional Mapbox Ground Imagery

Mapbox imagery is optional.

Configure it in the environment-appropriate Tracker Hub settings file:

```json
"Mapbox": {
  "AccessToken": "your-mapbox-access-token",
  "Style": "streets-v12"
}
```

When configured, Mapbox imagery is used as geographic context beneath the flight-path visualisations.

If _AccessToken_ is empty, the flight paths still work but no Mapbox ground imagery is displayed.

Invalid tokens, remote-service failures, or image-loading failures also fall back to a blank ground view without preventing the flight path itself from being displayed.

# Database and Live Tracking

The Tracker Hub database is used for persisted tracking history while current aircraft are maintained as live tracking state.

The same configured database is used for:

- Continuous tracking writes
- Historical searches
- Historical record details
- Flight-profile analysis
- Flight-path analysis

Historical browsing is read-only and can be used while live tracking continues.

The Integrated UI does not provide:

- Database editing
- Record deletion
- Generic SQL execution
- Database synchronisation
- Automatic transfer of tracking records into Flight Recorder

The [**Flight Recorder**](https://github.com/davewalker5/FlightRecorder) remains a separate application. It can consume the Tracker Hub's live SignalR feed, but its own recorded sighting data is not integrated with the Tracker Hub tracking database.

# Relationship to Other Applications

The Integrated UI and Tracker Hub form one application, but the wider ADS-B tracking system remains modular.

### Console Tracker

The Console Tracker remains independently usable for terminal-based tracking.

It shares the same general tracking configuration and command-line options as the Tracker Hub.

### Simulator

The Simulator remains a separate source of BaseStation-format messages and can be used as the message source for either the Console Tracker or Tracker Hub.

### Flight Recorder

[Flight Recorder](https://github.com/davewalker5/FlightRecorder) remains a separate application for manually recording aircraft sightings.

It can consume and display live information from the Tracker Hub through SignalR, but its stored sighting data is separate from Tracker Hub tracking records.

### Lookup Tool

Aircraft and flight lookup functionality remains separate from the Integrated UI except where existing lookup information is displayed alongside historical tracking records.

### Reporting Notebooks

The reporting notebooks remain available for:

- Experimental analysis
- Custom reporting
- Development of new visualisations
- Standalone output and export

The Integrated UI incorporates selected mature analysis features without turning the application into a general-purpose reporting or BI system.

# Current Scope

The Integrated UI currently provides:

- Live aircraft monitoring
- SignalR access to current aircraft updates
- Receiver-centred live radar
- Historical tracking-record search
- Historical record details
- Flight-profile charts
- Two-dimensional geographic flight paths
- Interactive three-dimensional flight paths
- Optional Mapbox geographic imagery

It does **not** provide:

- Tracker configuration editing
- Starting or stopping external ADS-B message sources
- Database modification
- A general-purpose report designer
- Arbitrary Python or notebook execution
- Global flight tracking
- Multi-receiver triangulation
- Collision prediction or separation alerts
- Certified air-traffic-control functionality

The overall design keeps live tracking, historical exploration, and commonly used analysis together in one browser interface while retaining the flexibility of the separate applications and reporting tools.
