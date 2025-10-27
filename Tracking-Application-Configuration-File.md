## Command Line Options and Configuration Settings

- The appsettings.json file in the console application project contains the following keys and command line options for specifying them on-the-fly:

| Option              | Short Form | Setting                | Description                                                                    |
| ------------------- | ---------- | ---------------------- | ------------------------------------------------------------------------------ |
| --help              | -h         | -                      | Show command line help                                                         |
| --app-timeout       | -a         | ApplicationTimeout     | Timeout (ms) after which the application will quit of no messages are recieved |
| --auto-lookup       | -al        | AutoLookup             | Automatically lookup aircraft and flights via the external APIs                |
| --cleardown         | -cd        | ClearDown              | Delete tracking records from the database before starting                      |
| --enable-sql-writer | -w         | EnableSqlWriter        | Log file path and name                                                         |
| --flight-api        | -fapi      | FlightApi              | Specify the name of an API to use for lookups                                  |
| --host              | -ho        | Host                   | Host to connect to for data stream                                             |
| --log-file          | -l         | LogFile                | Log file path and name                                                         |
| --max-rows          | -m         | MaximumRows            | Maximum number of rows displayed                                               |
| --max-altitude      | -maxa      | MaximumTrackedAltitude | Maximum altitude (ft) at which an aircraft will be tracked                     |
| --max-distance      | -maxd      | MaximumTrackedDistance | Maximum distance (Nm) at which an aircraft will be tracked                     |
| --log-level         | -ll        | MinimumLogLevel        | Minimum logging level (Debug, Info, Warning or Error)                          |
| --min-altitude      | -mina      | MinimumTrackedAltitude | Minimum altitude (ft) at which an aircraft will be tracked                     |
| --port              | -p         | Port                   | Port to connect to for data stream                                             |
| --tracking-profile  | -tpro      | -                      | Specify a JSON format tracking profile                                         |
| --latitude          | -la        | ReceiverLatitude       | Receiver latitude                                                              |
| --longitude         | -lo        | ReceiverLongitude      | Receiver longitude                                                             |
| --auto-restart      | -ar        | RestartOnTimeout       | Automatically restart the tracker after a timeout                              |
| --settings          | -s         | -                      | Specify an alternative application settings file                               |
| --read-timeout      | -t         | SocketReadTimeout      | Timeout (ms) for socket read operations                                        |
| --lock              | -k         | TimeToLock             | Time (ms) to locking of active database records                                |
| --recent            | -r         | TimeToRecent           | Time (ms) to 'recent' staleness                                                |
| --remove            | -x         | TimeToRemoval          | Time (ms) to removal of stale records                                          |
| --stale             | -st        | TimeToStale            | Time (ms) to 'stale' staleness                                                 |
| --behaviours        | -b         | TrackedBehaviours      | Specify a list of aircraft behaviours to track                                 |
| --track-position    | -tpos      | TrackPosition          | Set to true to record aircraft position over time                              |
| --verbose           | -v         | VerboseLogging         | Enable verbose logging at debug log level                                      |
| --writer-batch-size | -bs        | WriterBatchSize        | SQL write batch size                                                           |
| --writer-interval   | -i         | WriterInterval         | SQL write interval (ms)                                                        |

> [!NOTE]
> On low-powered hardware it is not recommended to enable live lookup - in such cases, offline lookup is recommended instead

## Additional Settings and Database Connection String

- The appsettings.json file in the console application project contains the following keys that are not mapped to command line options:

| Section             | Key                 | Command Line | Short Name | Purpose                                                                                      |
| ------------------- | ------------------- | ------------ | ---------- | -------------------------------------------------------------------------------------------- |
| ApplicationSettings | Columns             | -            | -          | Set of column definitions for columns to be included in the output                           |
| ApplicationSettings | ApiEndpoints        | -            | -          | Set of endpoint definitions for external APIs - see the external API integration sections    |
| ApplicationSettings | ApiServices         | -            | -          | Set of API service definitions for external APIs - see the external API integration sections |
| ConnectionStrings   | BaseStationReaderDB | -            | -          | SQLite connection string for the database                                                    |

- Values may also be passed using the indicated command line arguments, in which case the values are first read from the configuration file and then any values specified on the command line are then applied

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
