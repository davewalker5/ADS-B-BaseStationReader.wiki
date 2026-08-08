## Purpose and Scope

This page is the shared configuration reference for the two tracking applications:

- `BaseStationReader.Terminal`
- `BaseStationReader.TrackerHub`

Both applications construct the same `TrackerApplicationSettings`, use the same BaseStation connection and aircraft-lifecycle logic, and feed the same tracking and persistence pipeline. Keeping those settings here avoids duplicating a substantial contract across the Terminal and integrated UI documentation.

Settings that belong to only one surface remain in that application's page:

- Terminal table columns and row limits are described in [Console Application](Console%20Application.md).
- Kestrel, integrated UI, radar, database-browser, Mapbox and lookup settings are described in [Integrated UI and Signal R Hub](Integrated%20UI%20and%20Signal%20R%20Hub.md) and the relevant integrated UI pages.
- Reusable location and filter definitions are described in [Tracking Profiles](Tracking%20Profiles.md).

## Configuration Sources and Precedence

The applications read the `ApplicationSettings` section of `appsettings.json`. If a matching development settings file is present, the configuration-file resolver selects it in preference to the base file.

The effective tracking configuration is assembled in this order:

1. The default settings file, or the file selected by `--settings`
2. `ApplicationSettings__Host` and `ApplicationSettings__Port` environment variables
3. Command-line overrides
4. Values contained in a tracking profile selected with `--tracking-profile`

A tracking profile overrides receiver coordinates and elevation, altitude and distance limits, and tracked behaviours even when those values were supplied on the command line. In Tracker Hub, a previously selected UI profile may subsequently be restored when no explicit command-line profile was supplied.

The Tracker Hub's ASP.NET Core host also supports normal environment-specific configuration for its web, connection-string and UI sections. That host configuration is separate from the shared tracking-settings builder described above.

## Shared Application Settings

The supplied Terminal and Tracker Hub files use the same defaults except where noted.

| `ApplicationSettings` key      | Default                                                | Description                                                                                                         |
| ------------------------------ | ------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------- |
| `DefaultProfileName`           | `Default Location - All Traffic`                       | Name recorded when the base application settings, rather than a named profile, define the tracking criteria         |
| `Host`                         | `127.0.0.1`                                            | Hostname or address of the BaseStation message source                                                               |
| `Port`                         | `30003`                                                | TCP port of the BaseStation message source                                                                          |
| `SocketReadTimeout`            | `60000`                                                | Timeout for a socket read, in milliseconds                                                                          |
| `ApplicationTimeout`           | `600000`                                               | Period without tracker activity before the current tracking loop times out, in milliseconds; `0` disables it        |
| `RestartOnTimeout`             | `true`                                                 | Whether to restart the tracking loop after an application timeout                                                   |
| `TimeToRecent`                 | `60000`                                                | Age at which an aircraft becomes inactive/recent, in milliseconds                                                   |
| `TimeToStale`                  | `120000`                                               | Age at which an aircraft becomes stale, in milliseconds                                                             |
| `TimeToRemoval`                | `180000`                                               | Age at which an aircraft is removed from the live collection, in milliseconds                                       |
| `TimeToLock`                   | `900000`                                               | Observation gap that locks the previous persisted lifetime and starts a new one, in milliseconds                    |
| `LogFile`                      | Terminal: `AircraftTracker.log`; Hub: `TrackerHub.log` | Application log path and name                                                                                       |
| `MinimumLogLevel`              | `Info`                                                 | Minimum log severity: `Debug`, `Info`, `Warning` or `Error`                                                         |
| `VerboseLogging`               | `false`                                                | Enables additional diagnostic logging                                                                               |
| `TrackingLogSummaryInterval`   | `300000`                                               | Interval between operational tracker summaries, in milliseconds; `0` disables periodic summaries                    |
| `EnableSqlWriter`              | `true`                                                 | Enables persistence of tracking observations through the continuous writer                                          |
| `FlushWhileActive`             | `true`                                                 | Processes spooled database writes while a session is active; when `false`, writes remain queued until a later flush |
| `FlushOnStop`                  | `true`                                                 | Makes pending spool entries eligible for flushing when tracking stops                                               |
| `StopTimeout`                  | `10000`                                                | Maximum wait in milliseconds for a UI **Later** stop to release session resources before reporting a timeout        |
| `SpoolFolder`                  | `spool`                                                | Durable FIFO spool directory; a relative path is resolved from the SQLite database directory                        |
| `ReceiverLatitude`             | `51.470020`                                            | Receiver latitude in decimal degrees                                                                                |
| `ReceiverLongitude`            | `-0.454295`                                            | Receiver longitude in decimal degrees                                                                               |
| `ReceiverElevation`            | `null`                                                 | Receiver elevation in feet; commonly supplied by a tracking profile                                                 |
| `MaximumTrackedDistance`       | `50`                                                   | Maximum receiver-to-aircraft distance, in nautical miles; `null` means no distance limit                            |
| `MinimumTrackedAltitude`       | `null`                                                 | Minimum tracked altitude, in feet; `null` means no lower limit                                                      |
| `MaximumTrackedAltitude`       | `null`                                                 | Maximum tracked altitude, in feet; `null` means no upper limit                                                      |
| `TrackPosition`                | Terminal: `false`; Hub: `true`                         | Persists timestamped aircraft position records when SQL writing is enabled                                          |
| `TrackPositionDensity`         | Terminal: `false`; Hub: `true`                         | Persists position-density snapshots when SQL writing is enabled                                                     |
| `PositionDensityInterval`      | `300000`                                               | Interval between position-density snapshots, in milliseconds                                                        |
| `AircraftNotificationInterval` | `1000`                                                 | Minimum interval between forwarded and persisted updates for an aircraft, in milliseconds                           |
| `TrackedBehaviours`            | All behaviours                                         | Behaviours eligible for tracking: `Climbing`, `Descending`, `LevelFlight` and `Unknown`                             |

Lifecycle values should be ordered so that `TimeToRecent` is no greater than `TimeToStale`, which is no greater than `TimeToRemoval`. Position and density settings have no database effect when `EnableSqlWriter` is `false`.

At `Info`, the shared tracking core logs session start, periodic health summaries, accumulated aircraft additions and removals, and a final session summary. Individual aircraft lifecycle transitions are logged at `Debug`; per-observation and persistence tracing remains available through `VerboseLogging`.

## Shared Command-Line Options

Command-line values override the corresponding settings-file values. Boolean options require an explicit `true` or `false` value.

| Option                        | Short form | Setting or action                                       | Availability          |
| ----------------------------- | ---------- | ------------------------------------------------------- | --------------------- |
| `--help`                      | `-h`       | Show command-line help and exit                         | Both                  |
| `--settings`                  | `-s`       | Select an alternative application settings file         | Both                  |
| `--tracking-profile`          | `-tpro`    | Select a JSON tracking profile                          | Both                  |
| `--host`                      | `-ho`      | `Host`                                                  | Both                  |
| `--port`                      | `-p`       | `Port`                                                  | Both                  |
| `--read-timeout`              | `-t`       | `SocketReadTimeout`                                     | Both                  |
| `--app-timeout`               | `-a`       | `ApplicationTimeout`                                    | Both                  |
| `--auto-restart`              | `-ar`      | `RestartOnTimeout`                                      | Both                  |
| `--recent`                    | `-r`       | `TimeToRecent`                                          | Both                  |
| `--stale`                     | `-st`      | `TimeToStale`                                           | Both                  |
| `--remove`                    | `-x`       | `TimeToRemoval`                                         | Both                  |
| `--lock`                      | `-k`       | `TimeToLock`                                            | Both                  |
| `--log-file`                  | `-l`       | `LogFile`                                               | Both                  |
| `--log-level`                 | `-ll`      | `MinimumLogLevel`                                       | Both                  |
| `--verbose`                   | `-v`       | `VerboseLogging`                                        | Both                  |
| `--enable-sql-writer`         | `-w`       | `EnableSqlWriter`                                       | Both                  |
| `--latitude`                  | `-la`      | `ReceiverLatitude`                                      | Both                  |
| `--longitude`                 | `-lo`      | `ReceiverLongitude`                                     | Both                  |
| `--max-distance`              | `-maxd`    | `MaximumTrackedDistance`                                | Both                  |
| `--min-altitude`              | `-mina`    | `MinimumTrackedAltitude`                                | Both                  |
| `--max-altitude`              | `-maxa`    | `MaximumTrackedAltitude`                                | Both                  |
| `--behaviours`                | `-b`       | `TrackedBehaviours`, supplied as a comma-separated list | Both                  |
| `--track-position`            | `-tpos`    | `TrackPosition`                                         | Both                  |
| `--track-position-density`    | `-tpd`     | `TrackPositionDensity`                                  | Both                  |
| `--position-density-interval` | `-pdi`     | `PositionDensityInterval`                               | Both                  |
| `--flush-on-stop`             | `-fos`     | `FlushOnStop`                                           | Terminal only         |
| `--max-rows`                  | `-m`       | `MaximumRows`                                           | Terminal display only |

The parser currently advertises `--aircraft-interval` (`-ai`), but the settings builder does not apply its value. Configure `AircraftNotificationInterval` in the settings file until that implementation gap is resolved.

There are no command-line overrides for `DefaultProfileName`, `ReceiverElevation`, `FlushWhileActive`, `StopTimeout` or `SpoolFolder`.

## Database Connection

The SQLite connection string is stored separately from `ApplicationSettings`:

```json
{
  "ConnectionStrings": {
    "BaseStationReaderDB": "Data Source=aircrafttracker.db"
  }
}
```

The Terminal uses the supplied connection string directly. Tracker Hub's supplied connection string also enables connection pooling and a five-second default timeout, and the Hub enables WAL mode and a busy timeout during startup.

The spool directory is resolved relative to the database file's directory unless `SpoolFolder` is an absolute path. This keeps the database and its pending persistence work associated when a relative database location is changed.

## Surface-Specific Settings

The following keys may appear beside the shared settings but are not part of the shared tracking contract:

| Setting                                               | Surface     | Documentation                                                              |
| ----------------------------------------------------- | ----------- | -------------------------------------------------------------------------- |
| `Columns`                                             | Terminal    | Selects, orders and formats terminal table columns                         |
| `MaximumRows`                                         | Terminal    | Limits the number of displayed terminal rows; `0` means unlimited          |
| `RefreshInterval`                                     | Tracker Hub | Controls the live-aircraft UI refresh interval                             |
| `ScheduleStartTime`, `ScheduleEndTime`, `ApiServices` | Tracker Hub | Configure integrated schedules and external API services                   |
| `Kestrel`, `WebUi`, `Mapbox`, ASP.NET `Logging`       | Tracker Hub | Configure hosting and integrated UI features outside `ApplicationSettings` |

Keeping these details in the application-specific pages prevents this shared reference from becoming a duplicate of the complete Tracker Hub or Terminal configuration.

## Persistence Recommendations

The supplied defaults process durable spool entries while tracking and flush outstanding entries at shutdown. They are suitable for typical desktop and Raspberry Pi 4-class systems.

Set `FlushWhileActive` to `false` when database activity must be deferred during observation. With `FlushOnStop` enabled, the application can drain the backlog as tracking stops; otherwise it remains on disk for the Spool Replayer. A large backlog can extend shutdown time, and an interrupted flush safely leaves unprocessed entries in the spool.
