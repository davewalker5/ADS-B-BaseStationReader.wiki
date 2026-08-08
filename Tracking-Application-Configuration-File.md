`BaseStationReader.Terminal` is the command-line live tracker. It connects to a BaseStation-format TCP message source, maintains the current state of observed aircraft and presents that state as a continuously updated terminal table.

It uses the same tracking core, observation-session model, filtering rules and persistence pipeline as the integrated Tracker Hub, but is designed for unattended or lightweight operation without a browser. Typical uses include running beside a receiver, monitoring a remote `dump1090` feed, operating on a Raspberry Pi display, and validating a simulator or receiver connection.

The live display is rendered using [Spectre.Console](https://spectreconsole.net/).

![Console Application](https://github.com/davewalker5/ADS-B-BaseStationReader/blob/main/Diagrams/screenshot.png)


## How It Works

On startup, the application:

1. Reads `appsettings.json`, or an alternative settings file selected on the command line.
2. Applies supported environment-variable and command-line overrides.
3. Optionally loads a tracking profile.
4. Initialises file logging.
5. Applies outstanding Entity Framework migrations, creating or updating the SQLite database as required.
6. Connects to the configured BaseStation message source.
7. Creates an observation session containing the effective receiver and tracking settings.
8. Starts the tracker, live table and optional persistence writer.

Incoming messages are parsed by the shared aircraft tracker. Aircraft lifecycle events then add, update or remove rows in the terminal table. The display refreshes approximately every 100 milliseconds, while the rate at which aircraft events are published is controlled separately by `AircraftNotificationInterval`.

An observation session scopes the tracking records created during one run. Aircraft positions and position-density snapshots, when enabled, are associated with that session in the same way as data captured through Tracker Hub.


## Live Aircraft Table

Aircraft are identified by their ICAO 24-bit address. A newly displayed aircraft is inserted at the top of the table and keeps that row while its values are updated. When the tracker removes the aircraft, its row is removed and the remaining rows close up.

The default table includes:

| Column                 | Description                                    |
| ---------------------- | ---------------------------------------------- |
| ID                     | ICAO 24-bit aircraft address                   |
| Callsign               | Current operational callsign, when supplied    |
| Squawk                 | Current transponder code                       |
| Altitude               | Reported altitude                              |
| Speed                  | Ground speed                                   |
| Heading                | Reported track or heading                      |
| Latitude / Longitude   | Most recently reported position                |
| Vertical Rate          | Reported climb or descent rate                 |
| Distance               | Distance from the configured receiver location |
| First Seen / Last Seen | First and most recent message times            |
| Messages               | Number of messages processed for the aircraft  |

The visible columns, their order, headings and numeric or date formatting are configurable. A column can also show the assessed vertical behaviour beside its value:

- `↑` climbing
- `↓` descending
- `=` level flight
- `?` unknown

The default configuration places this indicator beside altitude.


## Aircraft Lifecycle

The row colour communicates the age of the latest aircraft message:

| Appearance | Status   | Meaning                                                                              |
| ---------- | -------- | ------------------------------------------------------------------------------------ |
| Normal     | Active   | Messages are currently being received                                                |
| Yellow     | Inactive | The aircraft has not been updated within the recent threshold                        |
| Red        | Stale    | The aircraft has not been updated within the stale threshold and is awaiting removal |

The `TimeToRecent`, `TimeToStale` and `TimeToRemoval` settings control these transitions. Removed aircraft disappear from the table. Persisted aircraft records remain reusable until the gap between observation timestamps reaches the separately configured `TimeToLock` interval.


## Tracking Scope

The application can restrict observations using:

- Receiver latitude and longitude
- Minimum and maximum altitude
- Maximum distance from the receiver
- Assessed aircraft behaviour: climbing, descending, level flight or unknown

These values can come from the settings file, command-line options or a reusable JSON tracking profile. A profile is applied after the other tracking values and therefore supplies the effective receiver position, elevation, altitude limits, distance limit and included behaviours for the run.

See [Tracking Profiles](Tracking-Profiles) for the profile format and supplied examples.


## Persistence and Deferred Writes

When `EnableSqlWriter` is enabled, aircraft snapshots and optional position data are placed in the durable, file-backed FIFO spool described in [Architecture](Architecture). Position-density snapshots can also be queued at the configured interval.

The persistence modes are controlled by these settings:

| Setting                   | Effect                                                      |
| ------------------------- | ----------------------------------------------------------- |
| `FlushWhileActive`        | Drains queued writes continuously while tracking is running |
| `FlushOnStop`             | Attempts to drain the remaining spool when tracking ends    |
| `SpoolFolder`             | Selects the folder containing the durable queue             |
| `TrackPosition`           | Records accepted aircraft positions over time               |
| `TrackPositionDensity`    | Generates and persists complete position-density snapshots  |
| `PositionDensityInterval` | Sets the snapshot interval in milliseconds                  |

Setting `FlushWhileActive` to `false` allows the terminal to capture traffic while deferring SQLite work. If the queue is not drained on exit, its records remain on disk and can be processed later with `BaseStationReader.SpoolReplayer`.

The time required to flush at shutdown depends on the number of pending writes and the host hardware. The application reports the pending count before processing the queue.

>[!IMPORTANT]
> For advice on recommended application settings to use while observing, please see the [Observing with the Persistent Queue](https://github.com/davewalker5/ADS-B-BaseStationReader/wiki/Observing-with-the-Persistent-Queue) section.

## Timeouts, Restart and Exit

`ApplicationTimeout` defines how long the application may receive no aircraft updates before the current tracking display ends. A value of `0` disables this application-level inactivity timeout.

When `RestartOnTimeout` is enabled, the application creates a fresh table and starts tracking again after an inactivity timeout. This is useful for a long-running receiver display that should recover automatically after a temporary interruption. An explicit user exit does not trigger an automatic restart.

Press **Esc** to leave the live display. If database writing is enabled, the application then reports and processes pending persistence requests before it exits.

`SocketReadTimeout` is distinct from `ApplicationTimeout`: it limits an individual read from the TCP message source, whereas the application timeout measures the period since the last aircraft update.


## Configuration and Command Line

Run the application with its default settings:

```text
BaseStationReader.Terminal
```

Show the generated command-line reference:

```text
BaseStationReader.Terminal --help
```

Connect to a different BaseStation endpoint:

```text
BaseStationReader.Terminal --host 192.168.1.20 --port 30003
```

Use an alternative settings file and tracking profile:

```text
BaseStationReader.Terminal --settings /path/to/appsettings.json --tracking-profile /path/to/profile.json
```

Override a focused set of tracking options for one run:

```text
BaseStationReader.Terminal --max-distance 25 --min-altitude 1000 --behaviours Climbing,Descending
```

Configuration is resolved in this order:

1. The default or selected settings file
2. `ApplicationSettings__Host` and `ApplicationSettings__Port` environment variables
3. Command-line overrides
4. Tracking-profile values for the fields contained in the profile

Boolean command-line options take an explicit `true` or `false` value. For example:

```text
BaseStationReader.Terminal --enable-sql-writer true --track-position true --flush-on-stop true
```

See [Tracking Application Configuration File](Tracking-Application-Configuration-File) for the complete option and settings reference.


## Customising the Display

The `Columns` collection in the application settings defines the terminal table. Each entry specifies:

- `Property` — the case-sensitive `TrackedAircraft` property to display
- `Label` — the column heading
- `Format` — the C# format string used for the value
- `ShowBehaviour` — whether to append the climb, descent or level-flight indicator

`MaximumRows` limits the number of aircraft shown. A value of `0` means unlimited rows. The row limit and column selection make it possible to create compact layouts for small screens while leaving the underlying tracking and persistence behavior unchanged.

![Raspberry Pi](https://github.com/davewalker5/ADS-B-BaseStationReader/blob/main/Diagrams/RaspberryPi.jpg)

## Logging

Operational messages and exceptions are written to the configured `LogFile`. `MinimumLogLevel` controls the normal threshold, and `VerboseLogging` enables additional diagnostic detail. The terminal table remains focused on current aircraft state, so the log is the primary source for connection, persistence and error diagnostics.
