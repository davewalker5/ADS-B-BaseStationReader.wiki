- The project includes a simulator that broadcasts messages in BaseStation format on the local machine
- A set of simulated aircraft, with random ICAO addresses and callsigns, are created
- At specified intervals, an MSG message with a random transmission type and a randomly selected aircraft is generated and sent to all connected clients
- Simulated aircraft have a configurable lifespan after which no further messages are sent from them, to simulate real behaviour and exercise the tracking lifecycle (see above)
- The simulator is intended for development use when no ADS-B receiver is available to provide a real message stream
- The simulator is controlled via an "appsettings.json" configuration file, supporting the following keys:

| Section             | Key              | Command Line    | Short Name | Purpose                                                                 |
| ------------------- | ---------------- | --------------- | ---------- | ----------------------------------------------------------------------- |
| ApplicationSettings | Port             | --port          | -p         | Port the simlator broadcasts on                                         |
| ApplicationSettings | SendInterval     | --send-interval | -s         | Interval at which messages are sent (ms)                                |
| ApplicationSettings | NumberOfAircraft | --number        | -n         | Number of active simulated aircraft                                     |
| ApplicationSettings | AircraftLifespan | --lifespan      | -ls        | Aircraft lifespan (ms)                                                  |
| ApplicationSettings | LogFile          | --log-file      | -l         | Path and name of the log file. If this is blank, no log file is created |
| ApplicationSettings | MinimumLogLevel  | --log-level     | -ll        | Minimum message severity to log (Debug, Info, Warning or Error)         |