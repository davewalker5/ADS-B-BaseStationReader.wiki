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
