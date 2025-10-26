## General Settings and Database Connection String

- The appsettings.json file in the console application project contains the following keys for controlling the application:

| Section              | Key                    | Command Line        | Short Name | Purpose                                                                                                                           |
| -------------------- | ---------------------- | ------------------- | ---------- | --------------------------------------------------------------------------------------------------------------------------------- |
| ApplicationSettings  | Host                   | --host              | -ho        | Host the reader connects to for reading messages                                                                                  |
| ApplicationSettings  | Port                   | --port              | -p         | Port the reader connects to for reading messages                                                                                  |
| ApplicationSettings  | SocketReadTimeout      | --read-timout       | -t         | Timeout, in ms, for read operations on the message stream                                                                         |
| ApplicationSettings  | ApplicationTimeout     | --app-timeout       | -a         | Timeout (ms) after which the terminal application will quit if no messages are recieved                                           |
| ApplicationSettings  | RestartOnTimeout       | --auto-restart      | -ar        | Automatically restart the tracker after a timeout                                                                                 |
| ApplicationSettings  | TimeToRecent           | --recent            | -r         | Threshold, in ms, after the most recent message at which an aircraft is considered "recent" (see states, below)                   |
| ApplicationSettings  | TimeToStale            | --stale             | -s         | Threshold, in ms, after the most recent message at which an aircraft is considered "stale" (see states, below)                    |
| ApplicationSettings  | TimeToRemoval          | --remove            | -x         | Threshold, in ms, after the most recent message at which an aircraft is removed from tracking (see states, below)                 |
| ApplicationSettings  | TimeToLock             | --lock              | -k         | Threshold, in ms, after which an active aircraft record is locked, having received no updates                                     |
| ApplicationSettings  | LogFile                | --log-file          | -l         | Path and name of the log file. If this is blank, no log file is created                                                           |
| ApplicationSettings  | MinimumLogLevel        | --log-level         | -ll        | Minimum message severity to log (Debug, Info, Warning or Error)                                                                   |
| ApplicationSettings  | VerboseLogging         | --verbose           | -v         | Enable verbose logging at debug log level                                                                                         |
| ApplicationSettings  | EnableSqlWriter        | --enable-sql-writer | -w         | Set to true to enable the SQL writer or false to disable it                                                                       |
| Application Settings | TrackPosition          | --track-position    | -tpos      | Set to true to record aircraft position over time                                                                                 |
| ApplicationSettings  | ClearDown              | --cleardown         | -cd        | If true, pre-existing aircraft tracking data (but not lookup data) is deleted on startup. Only works if the SQL Writer is enabled |
| ApplicationSettings  | AutoLookup             | --auto-lookup       | -al        | If true, aircraft are automatically looked-up using the external API. Only works if the SQL Writer is enabled                     |
| ApplicationSettings  | LiveApi                | --live-api          | --lapi     | Specify the name of the live API to use for flight and aircraft lookup - see the external API integration sections                |
| ApplicationSettings  | WriterInterval         | --writer-interval   | -i         | Interval, in ms, at which the writer writes batches of changes from the queue to the database                                     |
| ApplicationSettings  | WriterBatchSize        | --writer-batch-size | -b         | Maximum number of changes to consider on each WriterInterval                                                                      |
| ApplicationSettings  | MaximumRows            | --max-rows          | -m         | Maximum rows in the live table view at any one time or 0 for unlimited rows                                                       |
| ApplicationSettings  | ReceiverLatitude       | --latitude          | -la        | Receiver latitude, used in aircraft distance calculations                                                                         |
| ApplicationSettings  | ReceiverLongitude      | --longitude         | -lo        | Receiver longitude, used in aircraft distance calculations                                                                        |
| ApplicationSettings  | MaximumTrackedDistance | --max-distance      | -maxd      | Maximum distance (Nm) at which an aircraft will be tracked                                                                        |
| ApplicationSettings  | MinimumTrackedAltitude | --min-altitude      | -mina      | Minimum altitude (ft) at which an aircraft will be tracked                                                                        |
| ApplicationSettings  | MaximumTrackedAltitude | --max-altitude      | -maxa      | Maximum altitude (ft) at which an aircraft will be tracked                                                                        |
| ApplicationSettings  | TrackedBehaviours      | --behaviours        | -b         | A comma-separated list of one or more aircraft behaviours to track from Climbing, Descending and LevelFlight                      |
| ApplicationSettings  | Columns                | -                   | -          | Set of column definitions for columns to be included in the output                                                                |
| ApplicationSettings  | ApiEndpoints           | -                   | -          | Set of endpoint definitions for external APIs - see the external API integration sections                                         |
| ApplicationSettings  | ApiServices            | -                   | -          | Set of API service definitions for external APIs - see the external API integration sections                                      |
| ConnectionStrings    | BaseStationReaderDB    | -                   | -          | SQLite connection string for the database                                                                                         |

- Values may also be passed using the indicated command line arguments, in which case the values are first read from the configuration file and then any values specified on the command line are then applied

> [!NOTE]
> On low-powered hardware it is not recommended to enable live lookup - in such cases, historical lookup is recommended instead

## Column Definitions

- The Columns property in the ApplicationSettings section of the file contains a list of column definitions:

```json
[
  {
    "Property": "Address",
    "Label": "ID",
    "Format": ""
  },
  {
    "Property": "Callsign",
    "Label": "Callsign",
    "Format": ""
  },
  {
    "Property": "Latitude",
    "Label": "Latitude",
    "Format": "N5"
  }
]
```

- Each column definition contains the following items:

| Item     | Comments                                                                                 |
| -------- | ---------------------------------------------------------------------------------------- |
| Property | Case-sensitive name of the property on the Aircraft entity to be rendered in this column |
| Label    | Column title                                                                             |
| Format   | The C# format string used to render the property or blank for default formatting         |

- The application will show only the columns listed in this section of the configuration file, showing them in the order in which they appear here and formatted according to the format specifier
- The format string is passed to the ".ToString()" method to format the column

## Row Limits and Column Control

- The maximum row limit and custom column control are intended to support running the application on small screens
- The following shows the console application running on a Raspberry Pi with 3.5" LCD screen:

![Raspberry Pi](https://github.com/davewalker5/ADS-B-BaseStationReader/blob/main/Diagrams/RaspberryPi.jpg)

## Alternative Application Settings Files

An alternative configuration file can be specified using the following command line argument:


| Option     | Short Form | Description                                      |
| ---------- | ---------- | ------------------------------------------------ |
| --settings | -s         | Specify an alternative application settings file |

For example:

```bash
BaseStationReader.Terminal --settings /path/to/my/settings.json
```

This will ignore appsettings.json and load the application settings from the file "/path/to/my/settings.json".

It is recommended that alternative application settings files are created by copying the original appsettings.json and changing the values it contains to suit.

## Recommended Queued Writer Settings

The queued writer processes writes to the database and live API lookup requests.

The number of entries that the Queued Writer can write to the database in a given time period is dependent on the hardware running the application. Ideally, the values for the writer interval and batch size should be selected so that, when the timer fires, a complete batch can be written before the timer fires again.

This means the queue is cleared down as fast as the host machine is capable and minimises the number of entries to be flushed at the end of a tracking session when &lt;ESC&gt; is used to close the terminal application.

The following are host-based recommended settings:

| Host            | WriterInterval | WriterBatchSize | AutoLookup | TrackPosition      |
| --------------- | -------------- | --------------- | ---------- | ------------------ |
| Raspberry Pi 4B | 10000          | 1500            | false      | false <sup>1</sup> |
| Apple M4        | 30000          | 20000           | true       | true               |
| Other           | 30000          | 20000           | true       | true               |

__Notes:__

1. It is possible to enable position tracking on the Pi 4B but this may result in a delay on exiting the application while entries are flushed from the queue. It may also be necessary to adjust the queued writer parameters
