## Overview

The `BaseStationReader.Simulator` console application provides a local BaseStation-format TCP message stream for development and testing when a physical ADS-B receiver is not available.

The simulator:

- Listens on the configured port on the loopback interface, so clients must run on the same machine
- Maintains the configured number of active aircraft, replacing each aircraft when its randomly assigned lifespan expires
- Broadcasts each generated message to every connected TCP client
- Generates all eight `MSG` transmission types: identification, surface position, airborne position, airborne velocity, surveillance altitude, surveillance identity, air-to-air and all-call reply
- Updates moving aircraft positions once per second and emits a surface-position message for each update, in addition to the randomly selected message generated on every send interval
- Logs lifecycle information and, at `Debug` level, the generated BaseStation messages

Each simulated aircraft is assigned one of three behaviours:

- **Climbing** aircraft start at the receiver location and climb at a configured rate and take-off speed
- **Descending** aircraft start at a position calculated to bring them to the receiver location at the end of their lifespan
- **Level-flight** aircraft start within the configured maximum range of the receiver, at a random altitude and cruising speed

The receiver coordinates therefore influence the generated flight paths; they are not just descriptive metadata.

## Running the Simulator

The application reads defaults from `appsettings.json` in its working directory. Command-line values override the corresponding configuration-file values for that run. Press `Esc` to stop the simulator.

Use either of the following options to display the generated command-line help and exit:

| Option   | Short form | Description            |
| -------- | ---------- | ---------------------- |
| `--help` | `-h`       | Show command-line help |

Every option other than help expects exactly one value. Invalid or missing numeric values are reported by the command-line parser or fail while the settings are being constructed; ranges should therefore be kept internally consistent, with each minimum no greater than its corresponding maximum.

## Application Settings and Command-Line Overrides

All configuration-file keys below are in the `ApplicationSettings` section.

| Configuration key         |                 Default | Long option           | Short form | Description                                                                                   |
| ------------------------- | ----------------------: | --------------------- | ---------- | --------------------------------------------------------------------------------------------- |
| `Port`                    |                 `30003` | `--port`              | `-p`       | TCP port on which to broadcast data                                                           |
| `SendInterval`            |                   `100` | `--send-interval`     | `-s`       | Interval between randomly generated messages, in milliseconds                                 |
| `NumberOfAircraft`        |                    `10` | `--number`            | `-n`       | Number of concurrent simulated aircraft                                                       |
| `MinimumAircraftLifespan` |                 `60000` | `--min-lifespan`      | `-minls`   | Minimum aircraft lifespan, in milliseconds                                                    |
| `MaximumAircraftLifespan` |                `300000` | `--max-lifespan`      | `-maxls`   | Maximum aircraft lifespan, in milliseconds                                                    |
| `LogFile`                 | `ReceiverSimulator.log` | `--log-file`          | `-l`       | Log-file path and name                                                                        |
| `MinimumLogLevel`         |                  `Info` | `--log-level`         | `-ll`      | Minimum log level: `Debug`, `Info`, `Warning` or `Error`                                      |
| `MinimumAltitude`         |                  `4572` | `--min-altitude`      | `-minalt`  | Minimum altitude for level flight, in metres                                                  |
| `MaximumAltitude`         |                 `12192` | `--max-altitude`      | `-maxalt`  | Maximum level-flight altitude, and the upper limit applied during position updates, in metres |
| `MinimumTakeOffSpeed`     |                    `72` | `--min-takeoffspeed`  | `-mintos`  | Minimum speed for climbing aircraft, in metres per second                                     |
| `MaximumTakeOffSpeed`     |                    `82` | `--max-takeoffspeed`  | `-maxtos`  | Maximum speed for climbing aircraft, in metres per second                                     |
| `MinimumApproachSpeed`    |                    `67` | `--min-approachspeed` | `-minas`   | Minimum speed for descending aircraft, in metres per second                                   |
| `MaximumApproachSpeed`    |                    `76` | `--max-approachspeed` | `-maxas`   | Maximum speed for descending aircraft, in metres per second                                   |
| `MinimumCruisingSpeed`    |                   `231` | `--min-cruisespeed`   | `-mincs`   | Minimum speed for level-flight aircraft, in metres per second                                 |
| `MaximumCruisingSpeed`    |                   `247` | `--max-cruisespeed`   | `-maxcs`   | Maximum speed for level-flight aircraft, in metres per second                                 |
| `MinimumClimbRate`        |                     `7` | `--min-climbrate`     | `-mincr`   | Minimum climb rate, in metres per second                                                      |
| `MaximumClimbRate`        |                    `20` | `--max-climbrate`     | `-maxcr`   | Maximum climb rate, in metres per second                                                      |
| `MinimumDescentRate`      |                   `3.5` | `--min-descentrate`   | `-mindr`   | Minimum descent rate, in metres per second                                                    |
| `MaximumDescentRate`      |                     `4` | `--max-descentrate`   | `-maxdr`   | Maximum descent rate, in metres per second                                                    |
| `MaximumInitialRange`     |                 `55560` | `--max-range`         | `--maxr`   | Maximum initial distance of a level-flight aircraft from the receiver, in metres              |
| `ReceiverLatitude`        |            `51.4711123` | `--latitude`          | `-la`      | Receiver latitude in decimal degrees                                                          |
| `ReceiverLongitude`       |            `-0.4646874` | `--longitude`         | `-lo`      | Receiver longitude in decimal degrees                                                         |

The displayed defaults are those supplied with the application and represent a receiver near London Heathrow Airport. Adjust the coordinates when testing location-dependent behaviour elsewhere.

## Supplying Aircraft Addresses

By default, the simulator creates random six-character aircraft addresses. An optional command-line-only address file can provide known addresses instead, which is useful when testing tracking, local reference-data resolution and transient external API lookup behaviour.

| Option           | Short form | Description                                       |
| ---------------- | ---------- | ------------------------------------------------- |
| `--address-file` | `-af`      | Path to a text file containing aircraft addresses |

The file must contain one address per line with no header. Entries are accepted when they contain exactly six letters or digits; accepted entries are converted to uppercase. The simulator works through valid supplied addresses in order, skipping any that are currently in use. If every supplied address is in use, or the file contains no valid entries, it generates a random address instead.

For example:

```text
4CA836
8015A6
4CC52D
345359
406445
440469
400A5B
40749B
400B83
```
