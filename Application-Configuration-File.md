- The console and GUI applications use a common configuration file format, described in this section

## General Settings and Database Connection String

- The appsettings.json file in the console application project contains the following keys for controlling the application:

| Section             | Key                    | Command Line        | Short Name | Purpose                                                                                                           |
| ------------------- | ---------------------- | ------------------- | ---------- | ----------------------------------------------------------------------------------------------------------------- |
| ApplicationSettings | Host                   | --host              | -ho        | Host the reader connects to for reading messages                                                                  |
| ApplicationSettings | Port                   | --port              | -p         | Port the reader connects to for reading messages                                                                  |
| ApplicationSettings | SocketReadTimeout      | --read-timout       | -t         | Timeout, in ms, for read operations on the message stream                                                         |
| ApplicationSettings | ApplicationTimeout     | --app-timeout       | -a         | Timeout (ms) after which the terminal application will quit if no messages are recieved                           |
| ApplicationSettings | RestartOnTimeout       | --auto-restart      | -ar        | Automatically restart the tracker after a timeout                                                                 |
| ApplicationSettings | TimeToRecent           | --recent            | -r         | Threshold, in ms, after the most recent message at which an aircraft is considered "recent" (see states, below)   |
| ApplicationSettings | TimeToStale            | --stale             | -s         | Threshold, in ms, after the most recent message at which an aircraft is considered "stale" (see states, below)    |
| ApplicationSettings | TimeToRemoval          | --remove            | -x         | Threshold, in ms, after the most recent message at which an aircraft is removed from tracking (see states, below) |
| ApplicationSettings | TimeToLock             | --lock              | -k         | Threshold, in ms, after which an active aircraft record is locked, having received no updates                     |
| ApplicationSettings | LogFile                | --log-file          | -l         | Path and name of the log file. If this is blank, no log file is created                                           |
| ApplicationSettings | MinimumLogLevel        | --log-level         | -ll        | Minimum message severity to log (Debug, Info, Warning or Error)                                                   |
| ApplicationSettings | EnableSqlWriter        | --enable-sql-writer | -w         | Set to true to enable the SQL writer or false to disable it                                                       |
| ApplicationSettings | WriterInterval         | --writer-interval   | -i         | Interval, in ms, at which the writer writes batches of changes from the queue to the database                     |
| ApplicationSettings | WriterBatchSize        | --writer-batch-size | -b         | Maximum number of changes to consider on each WriterInterval                                                      |
| ApplicationSettings | RefreshInterval        | --ui-interval       | -b         | GUI live view refresh interval (ms)                                                                               |
| ApplicationSettings | MaximumRows            | --max-rows          | -m         | Maximum rows in the live table view at any one time or 0 for unlimited rows                                       |
| ApplicationSettings | ReceiverLatitude       | --latitude          | -la        | Receiver latitude, used in aircraft distance calculations                                                         |
| ApplicationSettings | ReceiverLongitude      | --longitude         | -lo        | Receiver longitude, used in aircraft distance calculations                                                        |
| ApplicationSettings | MaximumTrackedDistance | --max-distance      | -md        | Maximum distance (Nm) at which an aircraft will be tracked                                                        |  |
| ApplicationSettings | MaximumTrackedAltitude | --max-altitude      | -ma        | Maximum altitude (ft) at which an aircraft will be tracked                                                        |  |
| ApplicationSettings | TrackedBehaviours      | --behaviours        | -b         | A comma-separated list of one or more aircraft behaviours to track from Climbing, Descending and LevelFlight      |  |
| ApplicationSettings | Columns                | -                   | -          | Set of column definitions for columns to be included in the output                                                |
| ApplicationSettings | ApiEndpoints           | -                   | -          | Set of endpoint definitions for external APIs (GUI only)                                                          |
| ApplicationSettings | ApiServiceKeys         | -                   | -          | Set of API key definitions for external APIs (GUI only)                                                           |
| ConnectionStrings   | BaseStationReaderDB    | -                   | -          | SQLite connection string for the database                                                                         |

- Values may also be passed using the indicated command line arguments, in which case the values are first read from the configuration file and then any values specified on the command line are then applied

## Column Definitions

- The Columns property in the ApplicationSettings section of the file contains a list of column definitions:

```json
[
  {
    "Property": "Address",
    "Label": "ID",
    "Format": "",
    "Context": ""
  },
  {
    "Property": "Callsign",
    "Label": "Callsign",
    "Format": "",
    "Context": ""
  },
  {
    "Property": "Latitude",
    "Label": "Latitude",
    "Format": "N5",
    "Context": ""
  }
]
```

- Each column definition contains the following items:

| Item     | Comments                                                                                 |
| -------- | ---------------------------------------------------------------------------------------- |
| Property | Case-sensitive name of the property on the Aircraft entity to be rendered in this column |
| Label    | Column title                                                                             |
| Format   | The C# format string used to render the property or blank for default formatting         |
| Context  | Specifies the named context in which the column definition is used (GUI only)            |

- The application will show only the columns listed in this section of the configuration file, showing them in the order in which they appear here and formatted according to the format specifier
- For the Console application, the format string is passed to the ".ToString()" method to format the column
- For the GUI, the format specifier given in the column definitions is a "String.Format" string adhering to the guidelines in the following article:

[String.Format Method](https://learn.microsoft.com/en-us/dotnet/api/system.string.format?view=net-7.0)

- For the console application, the "Context" property is ignored
- For the GUI, it should be one of the following values:

| Value               | Applies To                                |
| ------------------- | ----------------------------------------- |
| Blank               | Live view and the database search results |
| TrackedAircraftGrid | Live view only                            |
| DatabaseGrid        | Database search results only              |

## Row Limits and Column Control

- The maximum row limit and custom column control are intended to support running the application on small screens
- The following shows the console application running on a Raspberry Pi with 3.5" LCD screen:

![Raspberry Pi](https://github.com/davewalker5/ADS-B-BaseStationReader/blob/main/Diagrams/RaspberryPi.jpg)
