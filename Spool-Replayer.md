## Overview

`BaseStationReader.SpoolReplayer` is a standalone console utility that drains pending tracking persistence requests from the durable FIFO spool into the configured SQLite database.

The Terminal tracker and Tracker Hub write aircraft updates, position observations and position-density snapshots to this spool before attempting to persist them. Entries can remain there when:

- Database writes are deliberately deferred with `FlushWhileActive` disabled
- A session is stopped and the user chooses to flush the queue later
- `FlushOnStop` is disabled
- A stop-time flush is cancelled
- A tracking process is interrupted before all queued work is handled

The replayer processes that work without starting another observation session.

## When to Use It

Use the Spool Replayer after the tracking application has stopped and the Terminal or Tracker Hub reports pending database writes. It is also useful after an unexpected shutdown when the spool still contains entries.

Do not run the replayer at the same time as a Terminal or Tracker Hub instance that uses the same spool and database. A single queue consumer and SQLite writer avoids competing ownership of the FIFO and database.

The replayer is not a database repair tool and cannot reconstruct observations that were never placed in the spool. It processes only the records present in the selected spool directory.

## Replay Process

When started, the utility:

1. Reads its application settings and command-line overrides.
2. Configures file logging.
3. Opens the configured SQLite database and applies pending Entity Framework Core migrations.
4. Resolves the spool directory relative to that database.
5. Reports the number of pending entries.
6. Attempts each entry serially in FIFO order.
7. Reports the number of entries remaining when replay finishes.

The spool can contain:

- Tracked-aircraft records
- Aircraft-position records
- Position-density snapshots, including their populated cells

FIFO ordering is significant because an aircraft update is queued before positions that depend on its persisted tracking record. Observation sessions themselves are created synchronously when tracking starts and are not spool entries; the target database must therefore contain the sessions referenced by the queued records.

Position-density snapshot headers and cells are written atomically. A complete snapshot is committed or rolled back as one database operation.

## Application Configuration

The utility reads `appsettings.json` from its application directory by default. If a corresponding `appsettings.Development.json` exists, it is selected in preference to the base file. Use `--settings` to select a different configuration file.

The supplied configuration is:

```json
{
  "ApplicationSettings": {
    "LogFile": "SpoolReplayer.log",
    "MinimumLogLevel": "Info",
    "VerboseLogging": false,
    "SpoolFolder": "spool",
    "TimeToLock": 900000
  },
  "ConnectionStrings": {
    "BaseStationReaderDB": "Data Source=aircrafttracker.db"
  }
}
```

### Settings Reference

| Section               | Key                   | Default                          | Description                                                                                                 |
| --------------------- | --------------------- | -------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| `ApplicationSettings` | `LogFile`             | `SpoolReplayer.log`              | Path and name of the replay log                                                                             |
| `ApplicationSettings` | `MinimumLogLevel`     | `Info`                           | Minimum log severity: `Debug`, `Info`, `Warning` or `Error`                                                 |
| `ApplicationSettings` | `VerboseLogging`      | `false`                          | Enables additional diagnostic logging                                                                       |
| `ApplicationSettings` | `SpoolFolder`         | `spool`                          | Directory containing the durable FIFO                                                                       |
| `ApplicationSettings` | `TimeToLock`          | `900000`                         | Age after which an existing tracked-aircraft record is locked when its address is resolved, in milliseconds |
| `ConnectionStrings`   | `BaseStationReaderDB` | `Data Source=aircrafttracker.db` | SQLite database that receives the replayed records                                                          |

`TimeToLock` should normally match the tracking application's setting so replay uses the same tracked-aircraft lifecycle rules as live persistence.

> [!IMPORTANT]
> The current lock check compares a queued aircraft's persisted `LastSeen` value with the wall-clock time at which replay occurs. If a backlog is already older than `TimeToLock`, an aircraft record can be locked before its later queued updates and positions are processed. Replay deferred for longer than the normal lock interval should therefore use a carefully chosen `TimeToLock` that exceeds the age of the backlog, or be performed promptly. Review the resulting records and replay log after processing an old queue.

### Resolving the Database and Spool

The settings file determines both sides of the replay:

- `BaseStationReaderDB` identifies the destination database.
- `SpoolFolder` identifies the source queue.

An absolute `SpoolFolder` is used directly. A relative value is resolved from the directory containing the configured SQLite database—not from the current working directory or the directory containing the settings file.

For example, these settings select `/srv/adsb/pending-writes`:

```json
{
  "ApplicationSettings": {
    "SpoolFolder": "pending-writes"
  },
  "ConnectionStrings": {
    "BaseStationReaderDB": "Data Source=/srv/adsb/aircrafttracker.db"
  }
}
```

The spool requires a file-backed SQLite database; an in-memory database cannot be used to resolve its location.

## Command-Line Options

Every option other than help expects exactly one value. Command-line values override the selected configuration file for the current run.

| Option           | Short form | Description                                               |
| ---------------- | ---------- | --------------------------------------------------------- |
| `--help`         | `-h`       | Show command-line help and exit                           |
| `--settings`     | `-s`       | Select an alternative application settings file           |
| `--spool-folder` | `-sf`      | Override the configured spool directory                   |
| `--log-file`     | `-l`       | Override the log-file path and name                       |
| `--log-level`    | `-ll`      | Override the minimum log level                            |
| `--verbose`      | `-v`       | Enable or disable verbose logging using `true` or `false` |

There are no command-line overrides for the database connection string or `TimeToLock`; place those values in the selected settings file.

## Examples

Display the generated command-line help:

```text
BaseStationReader.SpoolReplayer --help
```

Replay using the default settings:

```text
BaseStationReader.SpoolReplayer
```

Select the settings for a particular deployment and override its spool directory:

```text
BaseStationReader.SpoolReplayer \
  --settings /srv/adsb/appsettings.json \
  --spool-folder /srv/adsb/pending-writes
```

Enable detailed logging for a diagnostic run:

```text
BaseStationReader.SpoolReplayer --log-level Debug --verbose true
```

Typical console output identifies the selected spool and work count:

```text
Base Station Reader Spool Replayer v<version>
Output will be logged to SpoolReplayer.log
Spool: /path/to/spool
Pending writes: 492
Replay complete. Remaining writes: 0
```

The utility starts replay immediately; it does not offer record selection, a dry-run mode or an interactive confirmation prompt.

## Completion, Errors and Recovery

The remaining count describes queue entries, not guaranteed successful database writes. Each record is removed after its database attempt reaches an outcome. If an attempt fails, the failure is logged and that record is discarded so it cannot block every later FIFO entry. An unreadable spool record is likewise logged and discarded.

Always review `SpoolReplayer.log`, especially its warnings and errors. A final count of zero means the spool was drained; by itself it does not prove that every entry was persisted successfully.

If replay is interrupted before the current database attempt reaches an outcome, its unacknowledged entry remains at the head of the durable queue for a later run. Entries that already completed are not returned to the spool.

Before replaying important recovery data:

1. Stop applications using the same database and spool.
2. Confirm that the selected connection string and resolved spool path belong together.
3. Back up the database and spool while they are inactive. If the database uses WAL mode, include its `-wal` and `-shm` files in a coordinated backup.
4. Run the replayer and inspect both its console summary and log.
5. Verify the expected session, tracking, position and density data through the integrated Database views or a read-only database query.

> [!WARNING]
> Do not manually edit or reorder files inside the spool directory. Their layout and transaction state are managed by the persistent queue implementation.

## Related Configuration

The tracking applications control when work reaches or leaves the spool through:

- `EnableSqlWriter`
- `FlushWhileActive`
- `FlushOnStop`
- `SpoolFolder`
- `TrackPosition`
- `TrackPositionDensity`

See [Tracking Application Configuration File](Tracking%20Application%20Configuration%20File.md), [Integrated UI Live Tracker](Integrated%20UI%20Live%20Tracker.md), and [SQLite Database](SQLite%20Database.md) for the wider persistence workflow.
