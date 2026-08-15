The **Live Tracker** is organised around an observation session: a single tracking run that groups the aircraft records collected under one set of observing conditions.

The tabs follow the observation workflow:

> Session &rarr; Tracking &harr; Radar &harr; Position Density &rarr; Summary

Before tracking starts, only **Session** is available. Starting a session enables **Tracking**, **Radar**, **Position Density**, and **Summary**, then opens Tracking automatically.

Stopping a session captures its final live state and opens its completed Summary. Pending persistence requests may be flushed immediately or retained in the durable spool for later replay, depending on configuration and the choice made when stopping. The results tabs remain available for the most recently completed session:

- **Tracking** retains the final live-aircraft table.
- **Radar** retains the final plotted aircraft positions and selected display range.
- **Position Density** retains the completed density state and can reload the session's persisted positions.
- **Summary** continues to provide the persisted and operational session summary.

The completed-session state is retained in Tracker Hub process memory for the current Blazor circuit. Following links to Lookup, Database, or other integrated pages and then returning to Live Tracker restores the completed session and its last selected Live Tracker tab. It is not written to browser storage or the database as UI state, and is discarded when **New Session** is selected, the UI session ends, or Tracker Hub restarts. Without retained state, Live Tracker keeps its original default of showing only the Session tab.

Each session stores a historical snapshot of the effective tracking configuration rather than a reference to a profile that could later change. New aircraft tracking records are associated with the active session. Records created before observation sessions were introduced remain valid without a session association.

The Tracker connection indicator remains visible throughout the workflow. Once a session has started, the applicable operational tabs use a consistent status banner. During tracking it provides **Stop Session**; completed result tabs provide **New Session**. Session, Tracking, Radar, and Position Density also show cards for currently tracked aircraft, aircraft with positions, the active profile file, and the most recent update.

Feed liveness is measured from every non-empty raw BaseStation message, independently of aircraft filtering and the UI notification interval. When `ApplicationTimeout` expires, the log records the last raw-message time, elapsed period and configured timeout. Connection attempts, successful opens, end-of-stream, read timeouts and timeout-driven reconnect requests are also logged.

### Session

![Live Tracker — Session](https://github.com/davewalker5/ADS-B-BaseStationReader/blob/main/Diagrams/0100-live-tracker-session.png)

Use the **Session** tab to configure an observation before aircraft tracking begins.

The tab provides:

- A required session name
- Tracking-profile selection
- Receiver host and port
- A preview of the effective profile that will be recorded
- Equipment used for the observation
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

The session name is required and can contain up to 100 characters. It provides a short identity for the run in the Database session views. Session notes are optional, can contain up to 4,000 characters, and can record context such as the purpose of the observation, weather conditions, or other relevant details.

#### Session Equipment

The **Equipment** table records the receiver hardware and other equipment used for the observation. Its rows show the equipment type and equipment name. Select **Add** to open the equipment picker:

![Add Session Equipment](https://github.com/davewalker5/ADS-B-BaseStationReader/blob/main/Diagrams/0120-live-tracker-equipment.png)

Choose an equipment type to list registered equipment of that type that has not already been selected. Select an equipment row to add it to the session and close the dialog. Use the trash action in the Equipment table to remove an item before the session starts.

Equipment types and equipment records are maintained under **Database > Equipment Type** and **Database > Equipment**. If the required item is not available in the picker, add it to the equipment register before preparing the session.

Selected equipment is associated with the persisted observation session when tracking starts. Equipment cannot be changed from Live Tracker after the session has started, but its associations can be updated later through **Database > Session Editor** while no observation session is active.

Select **Start Session** to:

1. Resolve the effective tracking profile.
2. Connect to the configured receiver host and port.
3. Create and persist a new observation session.
4. Store the session name, receiver details, effective profile snapshot, selected equipment, and optional notes.
5. Begin aircraft tracking.
6. Open the **Tracking** tab.

Once started, the session name, profile, receiver endpoint, equipment, and notes remain read-only for the lifetime of the active session. This preserves a stable account of the conditions under which its aircraft were observed. The name, equipment associations, and notes can be edited later through the Database Session Editor after tracking has stopped. The recorded tracking profile and receiver endpoint remain fixed.

While a session is running, the Session tab shows the shared session-status banner and **Stop Session** action. It also shows the common aircraft, positioned-aircraft, profile, and latest-update cards. After stopping, the banner identifies the session as complete and the final card values remain available until a new session is prepared.

### Stopping and Pending Writes

>[!IMPORTANT]
> For advice on recommended application settings to use while observing, please see the [Observing with the Persistent Queue](https://github.com/davewalker5/ADS-B-BaseStationReader/wiki/Observing-with-the-Persistent-Queue) section.

When database writing is enabled, persistence requests first enter a durable, file-backed FIFO spool. What happens when **Stop Session** is selected depends on the queue and persistence settings:

- If the queue is empty, the session stops immediately.
- If entries are pending and `FlushOnStop` is enabled, the UI offers **Later** or **Flush now**.
- **Later** stops the session and retains the pending entries on disk.
- **Flush now** displays progress showing entries written and remaining.
- **Cancel flush** stops draining the queue and retains all unprocessed entries.
- If `FlushOnStop` is disabled, pending entries are retained without first showing the choice dialog.

#### Choosing Whether to Flush

![Pending database writes](https://github.com/davewalker5/ADS-B-BaseStationReader/blob/main/Diagrams/0425-live-tracker-session-stop.png)

When pending entries are detected and `FlushOnStop` is enabled, the **Flush queued entries?** dialog shows the current FIFO queue size and asks whether those entries should be written before the session finishes stopping.

- **Later** completes the stop without draining the queue. The entries remain in the durable spool in FIFO order and can be processed during a later tracking run or with the Spool Replayer.
- **Flush now** begins an immediate serial write of the queued entries and replaces the choice dialog with the flush-progress view.

Choosing **Later** does not abandon or delete the pending observations. It controls only whether the database work is attempted as part of the current stop operation.

Choosing **Later** also closes the writer intake and cancels its active database operation before the remaining session components are awaited. The wait is bounded by `StopTimeout` (10 seconds by default). If a component does not release its resources within that period, the page reports a timeout instead of remaining indefinitely at **Stopping…**; cancellation remains active and the Spool Replayer must not be started until Tracker Hub has released the spool.

The number shown in the choice dialog is a snapshot taken when **Stop Session** is selected. The total shown by the progress view is established when draining actually begins, after the tracker and writer have entered their stop sequence, so the two totals can differ if final persistence requests enter the spool during that transition.

#### Monitoring or Cancelling the Flush

![FIFO queue flush progress](https://github.com/davewalker5/ADS-B-BaseStationReader/blob/main/Diagrams/0450-live-tracker-fifo-flush.png)

The **Flushing queued entries** dialog remains open while the FIFO is drained. Its progress bar and status text show:

- The total number of entries present when flushing began
- How many entries have been written
- How many remain in the spool

Entries are attempted one at a time in their original queue order. The session completes normally when the queue has been drained.

Select **Cancel flush** to request cancellation of the remaining work. The button changes to **Cancelling…** while the current operation reaches a safe stopping point. Entries already processed remain processed; entries not yet processed stay in the durable spool and the UI reports that they are available for later replay. Cancelling the flush does not cancel or delete the completed observation session.

Whenever entries remain, the UI reports their count and directs the user to the standalone Spool Replayer. Retaining entries does not discard the observation; they remain in FIFO order for a later database attempt.

This workflow is especially relevant when `FlushWhileActive` is disabled, because all aircraft, position, and position-density writes are deliberately accumulated in the spool during tracking. A completed Summary can therefore combine final in-memory operational counters with persisted aggregates that do not yet include the retained queue. Replaying the spool later brings the database up to date.

### Tracking

![Live Tracker — Tracking](https://github.com/davewalker5/ADS-B-BaseStationReader/blob/main/Diagrams/0200-live-tracker-tracking.png)

The **Tracking** tab is the real-time operational view of aircraft currently maintained by the Tracker Hub. During an active session it reflects the tracker's current in-memory state rather than historical database records. When the session stops, Tracker Hub takes an independent snapshot before the authoritative live collection is cleared, allowing the final view to remain available.

It shows:

- Active-session status and profile
- Number of currently tracked aircraft
- Number of currently tracked aircraft with latitude and longitude
- Active tracking-profile file
- Time of the most recent tracker update
- A filterable live-aircraft table
- Current telemetry for each aircraft
- Links to Radar, historical Tracking Records, and transient lookup
- The **Stop Session** action

Configuration controls are deliberately unavailable while tracking.

Select **Stop Session** to snapshot the final table, complete the configured queue workflow, and open the **Summary** tab. The completed Tracking tab remains filterable and sortable, and its Database, Radar, and Lookup links continue to work. Select **New Session** from the completed view to discard the retained UI results and return to editable session preparation. This does not delete the observation session or its database records.

#### Live Aircraft Table

Aircraft are identified internally by their ICAO 24-bit address.

| Column    | Description                                   |
| --------- | --------------------------------------------- |
| Callsign  | Current operational callsign when available   |
| ICAO      | ICAO 24-bit aircraft address                  |
| Status    | Current aircraft lifecycle state              |
| Altitude  | Reported altitude                             |
| V/S       | Vertical rate                                 |
| Speed     | Ground speed                                  |
| Lat/Lng   | Most recently reported latitude and longitude |
| Heading   | Reported track or heading                     |
| Distance  | Distance from the configured receiver         |
| Messages  | Number of messages processed                  |
| Last seen | Time of the most recent message               |
| Lookup    | Opens transient aircraft and flight lookup    |

The table can be filtered by callsign or ICAO address and sorted by callsign, ICAO address, altitude, distance, or last-seen time. Its default arrival order keeps aircraft in stable row positions while telemetry changes. Select a row to open a detail panel containing its current status, squawk, assessed behaviour, position, speed, vertical rate, track, and distance.

The callsign, ICAO address, and distance values are navigation links:

- Select a **callsign** to search historical Tracking Records for that callsign.
- Select an **ICAO address** to search historical Tracking Records for that aircraft.
- Select a **distance** to open Radar with that aircraft selected.

Selecting **Lookup** opens **Lookup > Aircraft and Flights** with the aircraft identifiers populated. The lookup is interactive and transient, and remains separate from persistent historical enrichment.

#### Tracking Status

Aircraft move through a defined lifecycle:

| Status       | Meaning                                                                                                                                                        |
| ------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Active**   | Messages are currently being received                                                                                                                          |
| **Inactive** | Messages were received recently but are not currently arriving                                                                                                 |
| **Stale**    | No messages have been received for longer and removal is pending                                                                                               |
| **Locked**   | The persisted tracking record has been closed against further database updates; this is primarily a persistence state rather than a normal live-row transition |

During tracking, an aircraft removed from the live tracking collection is also removed from the Tracking and Radar displays. Stopping captures the aircraft still displayed at that point; this final snapshot is then stable for the completed-session view.

### Radar

![Live Radar](https://github.com/davewalker5/ADS-B-BaseStationReader/blob/main/Diagrams/0300-live-radar.png)

The **Radar** tab provides a receiver-relative view of aircraft currently being tracked. During tracking it shares the Live Tracker connection and live-aircraft state. After stopping, it remains available and plots the final aircraft snapshot retained for that completed session.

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
- Most recent tracker update

Only aircraft with sufficient position data can be plotted. Aircraft without a usable position remain part of the live tracking state but are not placed at an artificial location.

#### Radar Range

The displayed range can be changed without altering the active tracking profile. Available display ranges may include 10, 25, 50, 100, and 200 nautical miles. The final selected range is retained with the circuit-local completed-session view when navigating to other integrated pages.

The range controls only the display. Tracking remains governed by the active profile and tracker configuration.

#### Aircraft Selection

Selecting a target displays its current telemetry in the radar detail panel.

Selecting a distance in the Tracking table opens Radar with the corresponding aircraft selected. The detail panel also provides a **Lookup** action that carries the selected ICAO address and callsign into **Lookup > Aircraft and Flights**.

Targets in the completed-session Radar remain selectable. The normal disconnected overlay is suppressed because disconnection is expected after stopping and the shared banner already identifies the session as complete. Select **New Session** to clear the retained Radar view.

#### Radar Trails

Radar can retain a recent trail for displayed aircraft. Trail behaviour is controlled by settings such as:

```text
TrailSeconds
MaximumTrailPoints
MaximumTrailAircraft
```

Old trail points are discarded automatically. When an aircraft leaves the live tracking collection, its target and trail are removed.

### Position Density

![Live Tracker — Position Density](https://github.com/davewalker5/ADS-B-BaseStationReader/blob/main/Diagrams/0350-live-position-density.png)

The **Position Density** tab plots where accepted aircraft positions have been concentrated during the represented observation session. It never combines the selected session with earlier or unrelated sessions.

The tab provides:

- The shared session-status banner and tracker cards
- Automatic recalculation while the tab is open and tracking is active
- A **New Session** action after tracking has stopped
- Position, occupied-bin, and peak-density counts
- A receiver-centred geographic hexagonal density plot
- Loading, empty-session, no-position, and calculation-error states

Entering Position Density refreshes the active in-memory density state and performs a complete, session-scoped retrieval of positions already persisted. While tracking remains active and this tab is selected, incoming live-state changes trigger automatic in-memory recalculation; there is no separate Refresh button. Retrieval and aggregation run asynchronously, superseded requests are cancelled or discarded, and a response for an earlier session cannot overwrite the current result.

Only positions belonging to the explicit session identifier are included. Persisted rows are linked through that session's aircraft records, while the active-session accumulator receives accepted positions directly from the tracking lifecycle. Records without valid latitude and longitude are excluded. The calculation uses no external mapping, lookup, or charting service.

Position-density tracking requires aircraft-position tracking and position-density tracking to be enabled. Periodic complete density snapshots may also be queued for persistence at `PositionDensityInterval`; these snapshots support later replay and reporting but are separate from rendering the current plot.

#### Stable Density Grid

The plot uses a stable 45-column hexagonal grid. Its geographic bounds come from the receiver location and maximum range stored with the session, so newly observed extrema do not move earlier observations into different cells. Legacy sessions without usable receiver configuration use fixed world bounds.

Within the selected session, the displayed density state is monotonic:

- Once a cell is occupied, recalculation does not make it empty.
- A cell count can stay unchanged or increase, but cannot decrease.
- New cells appear as accepted or newly persisted positions occupy them.
- Fill colours may change as the peak count and colour scale increase.

The minimum density colour and persistent cell outline keep low-count occupied cells visible against the dark background. The completed session can be revisited after navigating elsewhere in the same UI circuit. Entering the tab reloads persisted positions for that session and merges them with any retained in-memory density state. If writes were deferred and Tracker Hub is restarted before replay, only positions already present in SQLite are available to reconstruct the plot.

### Summary

![Live Tracker — Session Summary](https://github.com/davewalker5/ADS-B-BaseStationReader/blob/main/Diagrams/0400-live-tracker-session-summary.png)

The **Summary** tab provides a read-only snapshot combining persisted observation data with operational counters retained for the current session.

It is available while a session is active and after it has stopped. Select **Refresh** to rebuild the snapshot from the database and current operational state. After **Stop Session**, the summary is generated automatically after the selected queue workflow completes and remains available as part of the retained completed session. If writes were retained for later replay, persisted measures can temporarily lag the operational counters.

The Summary status banner places **Refresh** beside **Stop Session** while tracking. Once complete, **New Session** replaces Stop Session and returns the workflow to editable session preparation.

The summary includes:

- **Session** — start time, last recorded activity, observed duration, profile, receiver location, tracking limits, included behaviours, and notes
- **Tracking** — distinct aircraft and callsigns, currently tracked aircraft, aircraft with accepted positions, accepted position records, and processed messages
- **Local aircraft identification** — current aircraft resolved from local reference data and current aircraft without a local match
- **Local flight identification** — current callsigns resolved from local flight mappings, unresolved callsigns, and aircraft without a callsign
- **Transient lookup** — distinct aircraft and flights still resolved in the process-memory API response cache
- **Session highlights** — lowest and highest observed altitude, furthest observed aircraft, and longest observed aircraft

The Summary combines persisted SQLite aggregates with the current session's in-memory operational state. Select **Refresh** to rebuild both parts of the snapshot. It remains read-only and does not add reporting data or additional persistence to the tracking workflow.

#### Tracking

The Tracking section includes these operational counters:

| Value                   | Description                                                       |
| ----------------------- | ----------------------------------------------------------------- |
| Distinct aircraft       | Unique ICAO addresses accepted since the session began            |
| Distinct callsigns      | Unique non-empty callsigns observed since the session began       |
| Aircraft with positions | Unique aircraft for which an accepted position was observed       |
| Currently tracked       | Aircraft currently present in the tracker's live collection       |
| Position records        | Accepted aircraft-position observations during the session        |
| Messages processed      | Valid, accepted BaseStation messages processed during the session |

Distinct identity, position-observation, and message counters are held in memory, increase monotonically during the session, and retain their final values after tracking stops. Because the position measures count accepted observations rather than successful SQLite writes, they remain representative when persistence is deferred or a queue backlog exists.

#### Local Aircraft Identification

This section compares the ICAO addresses of currently tracked aircraft with aircraft reference records in the local SQLite database:

- **Aircraft locally resolved** — distinct current ICAO addresses found in local aircraft reference data
- **Aircraft unresolved** — distinct current ICAO addresses without a local aircraft reference record

These checks are read-only and are performed through the aircraft database manager. They do not trigger an external lookup or store new aircraft data.

#### Local Flight Identification

This section compares distinct callsigns from currently tracked aircraft with flight mappings in the local SQLite database:

- **Flights locally resolved** — distinct current callsigns found in local flight reference data
- **Flights unresolved** — distinct current callsigns without a local flight mapping
- **Aircraft without callsign** — current aircraft for which flight matching cannot yet be attempted

Local flight identification is deliberately separate from transient external lookup results.

#### Transient Lookup

The Transient Lookup section reports successful aircraft and flight API results that are still retained in the existing process-memory response cache:

- **Aircraft transiently resolved**
- **Flights transiently resolved**

The values count distinct API-resolved identities, not local database matches. Cache entries expire according to their configured lifetime and are lost when Tracker Hub exits. Summary does not persist transient responses, introduce another cache, or make additional API requests.

These operational Summary sections intentionally contain no charts, trends, historical comparisons, or cross-session reporting; those remain the responsibility of the historical Summary measures, Database browser, and external reporting notebooks.
