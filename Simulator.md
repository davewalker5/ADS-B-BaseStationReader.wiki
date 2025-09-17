- The project includes a simulator that broadcasts messages in BaseStation format on the local machine
- A set of simulated aircraft, with random ICAO addresses and callsigns, are created
- At specified intervals, an MSG message with a random transmission type and a randomly selected aircraft is generated and sent to all connected clients
- Simulated aircraft have a configurable lifespan after which no further messages are sent from them, to simulate real behaviour and exercise the tracking lifecycle (see above)
- The simulator is intended for development use when no ADS-B receiver is available to provide a real message stream
- The simulator is controlled via an "appsettings.json" configuration file, supporting the following keys:

| Section             | Key                     | Option              | Short Form | Description                                             |
| ------------------- | ----------------------- | ------------------- | ---------- | ------------------------------------------------------- |
| ApplicationSettings | Port                    | --port              | -p         | Port to send data on                                    |
| ApplicationSettings | SendInterval            | --send-interval     | -s         | Message send interval (ms)                              |
| ApplicationSettings | NumberOfAircraft        | --number            | -n         | Number of concurrent simulated aircraft                 |
| ApplicationSettings | MinimumAircraftLifespan | --min-lifespan      | -minls     | Minimum simulated aircraft lifespan (ms)                |
| ApplicationSettings | MaximumAircraftLifespan | --max-lifespan      | -maxls     | Maximum simulated aircraft lifespan (ms)                |
| ApplicationSettings | LogFile                 | --log-file          | -l         | Log file path and name                                  |
| ApplicationSettings | MinimumLogLevel         | --log-level         | -ll        | Minimum logging level (Debug, Info, Warning or Error)   |
| ApplicationSettings | MinimumAltitude         | --min-altitude      | -minalt    | Minimum altitude in metres for aircraft in level flight |
| ApplicationSettings | MaximumAltitude         | --max-altitude      | -maxalt    | Maximum altitude in metres for aircraft in level flight |
| ApplicationSettings | MinimumTakeOffSpeed     | --min-takeoffspeed  | -mintos    | Minimum take off speed in m/s                           |
| ApplicationSettings | MaximumTakeOffSpeed     | --max-takeoffspeed  | -maxtos    | Maximum take off speed in m/s                           |
| ApplicationSettings | MinimumApproachSpeed    | --min-approachspeed | -minas     | Minimum approach speed in m/s                           |
| ApplicationSettings | MaximumApproachSpeed    | --max-approachspeed | -maxas     | Maximum approach speed in m/s                           |
| ApplicationSettings | MinimumCruisingSpeed    | --min-cruisespeed   | -mincs     | Minimum cruising speed in m/s                           |
| ApplicationSettings | MaximumCruisingSpeed    | --max-cruisespeed   | -maxcs     | Maximum cruising speed in m/s                           |
| ApplicationSettings | MinimumClimbRate        | --min-climbrate     | -mincr     | Minimum climbing rate in m/s                            |
| ApplicationSettings | MaximumClimbRate        | --max-climbrate     | -maxcr     | Maximum climbing rate in m/s                            |
| ApplicationSettings | MinimumDescentRate      | --min-descentrate   | -mindr     | Minimum descent rate in m/s                             |
| ApplicationSettings | MaximumDescentRate      | --max-descentrate   | -maxdr     | Maximum descent rate in m/s                             |
| ApplicationSettings | MaximumInitialRange     | --max-range         | --maxr     | Maximum initial distance to an aircraft in m            |
