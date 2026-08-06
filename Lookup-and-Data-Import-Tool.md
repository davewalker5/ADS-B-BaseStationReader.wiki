## Overview

`BaseStationReader.Lookup` is a command-line utility for transient lookup and persistent reference-data administration. It can:

- Resolve an aircraft from its ICAO 24-bit address
- Resolve a flight from its callsign
- Retrieve airport schedules
- Retrieve and decode METAR and TAF reports
- Import aircraft, airlines, airports, flights, manufacturers and aircraft models from CSV files
- Add and list aircraft-address and callsign exclusions

Aircraft and flight resolution is local-first. The tool checks the local SQLite reference database before consulting the configured external service. Business data returned by an external API is transient: it is displayed for the current command and is not written to the reference database or a persistent cache.

The tool uses the same lookup, import and database components as the integrated UI, but is suited to scripts, terminal workflows and bulk file processing. It applies outstanding database migrations when it starts.


## Running the Tool

Show the generated command reference:

```text
BaseStationReader.Lookup --help
```

Look up an aircraft or flight:

```text
BaseStationReader.Lookup --aircraft 406B90
BaseStationReader.Lookup --flight BAW7W
```

Select an API service for a single command:

```text
BaseStationReader.Lookup --aircraft 406B90 --aircraft-api AeroDataBox
BaseStationReader.Lookup --flight BAW7W --flight-api AirLabs
```

Multiple compatible actions may be supplied in one invocation. They are processed in the application's fixed workflow order rather than the order in which options appear.


## Application Settings

The application reads `appsettings.json` from its working directory. Unlike the tracking application, it does not provide a command-line option for selecting another settings file.

| Section               | Key                   | Purpose                                                                                  |
| --------------------- | --------------------- | ---------------------------------------------------------------------------------------- |
| `ApplicationSettings` | `LogFile`             | Path and name of the log file; no file is created when blank                             |
| `ApplicationSettings` | `MinimumLogLevel`     | Minimum severity to log: `Debug`, `Info`, `Warning` or `Error`                           |
| `ApplicationSettings` | `AircraftApi`         | Default external service for transient aircraft lookup                                   |
| `ApplicationSettings` | `FlightApi`           | Default external service for transient flight lookup                                     |
| `ApplicationSettings` | `WeatherApi`          | Default external service for METAR and TAF lookup                                        |
| `ApplicationSettings` | `ReceiverLatitude`    | Configured receiver latitude; retained as a supported setting and command-line override  |
| `ApplicationSettings` | `ReceiverLongitude`   | Configured receiver longitude; retained as a supported setting and command-line override |
| `ApplicationSettings` | `ScheduleStartTime`   | Default start of today's schedule window in `HH:mm` form                                 |
| `ApplicationSettings` | `ScheduleEndTime`     | Default end of today's schedule window in `HH:mm` form                                   |
| `ApplicationSettings` | `ApiServices`         | Service credentials, rate limits and endpoint definitions                                |
| `ConnectionStrings`   | `BaseStationReaderDB` | SQLite database connection string                                                        |

Command-line values override their corresponding application settings. See [External API Integrations](External-API-Integrations) for supported providers, endpoint configuration and the transient-data policy.


## Command-Line Options

| Option                   | Short form | Values                               | Description                                   |
| ------------------------ | ---------- | ------------------------------------ | --------------------------------------------- |
| `--help`                 | `-h`       | None                                 | Show command-line help                        |
| `--aircraft`             | `-a`       | ICAO address                         | Look up and tabulate an aircraft              |
| `--aircraft-api`         | `-aapi`    | Service                              | Override the configured aircraft API          |
| `--flight`               | `-f`       | Callsign                             | Look up and tabulate a flight                 |
| `--flight-api`           | `-fapi`    | Service                              | Override the configured flight API            |
| `--airport-schedule`     | `-as`      | Airport/file, optionally from and to | Retrieve and tabulate airport schedules       |
| `--metar`                | `-m`       | Airport ICAO                         | Retrieve and decode current airport weather   |
| `--taf`                  | `-t`       | Airport ICAO                         | Retrieve and decode an airport forecast       |
| `--weather-api`          | `-wapi`    | Service                              | Override the configured weather API           |
| `--import-aircraft`      | `-imac`    | CSV file                             | Import aircraft definitions                   |
| `--import-airlines`      | `-ia`      | CSV file                             | Import airline definitions                    |
| `--import-airports`      | `-iap`     | CSV file                             | Import airport definitions                    |
| `--import-flights`       | `-if`      | CSV file                             | Import flight definitions                     |
| `--import-manufacturers` | `-ima`     | CSV file                             | Import manufacturer definitions               |
| `--import-models`        | `-imo`     | CSV file                             | Import aircraft-model definitions             |
| `--exclude-address`      | `-exa`     | ICAO address                         | Add an aircraft address to the exclusion list |
| `--exclude-callsign`     | `-exc`     | Callsign                             | Add a callsign to the exclusion list          |
| `--list-exclusions`      | `-lex`     | None                                 | List excluded addresses and callsigns         |
| `--log-file`             | `-l`       | File                                 | Override the log-file path                    |
| `--log-level`            | `-ll`      | Severity                             | Override the minimum log level                |
| `--latitude`             | `-la`      | Decimal degrees                      | Override the configured receiver latitude     |
| `--longitude`            | `-lo`      | Decimal degrees                      | Override the configured receiver longitude    |


## Transient Lookup

### Aircraft and Flights

Aircraft lookup accepts a six-character ICAO address and displays fields such as registration, manufacturer, model and age when available. Flight lookup accepts a callsign and may display the flight identifiers, airline, origin, destination and aircraft details returned by the configured resolution path.

```text
BaseStationReader.Lookup --aircraft 406B90
BaseStationReader.Lookup --flight BAW7W
```

Local reference records are used preferentially. If local data is insufficient, the configured service may be queried. The resulting API business data is displayed but is not imported automatically.

### Airport Schedules

Schedule lookup uses the configured AeroDataBox schedules endpoint. The first value can be either one airport IATA code or a text file containing one IATA code per line.

With one value, the tool uses today's `ScheduleStartTime` and `ScheduleEndTime`:

```text
BaseStationReader.Lookup --airport-schedule LHR
BaseStationReader.Lookup --airport-schedule /path/to/airports.txt
```

Supply three values to choose an explicit interval. Values containing spaces must be quoted for the shell:

```text
BaseStationReader.Lookup --airport-schedule LHR "2026-08-06 09:00" "2026-08-06 12:00"
```

The end must be later than the start. Schedule results are tabulated and are not persisted.

### Weather

METAR and TAF commands accept an airport ICAO code. The raw provider report is shown first, followed by a human-readable decoding. If a non-standard report cannot be decoded completely, the raw report remains available.

```text
BaseStationReader.Lookup --metar EGLL
BaseStationReader.Lookup --taf EGLL --weather-api SkyLink
```

The selected weather service must define the requested endpoint type. Weather results are transient and are not persisted.


## Exclusions

Exclusions prevent selected aircraft addresses or callsigns from being accepted by the tracker:

```text
BaseStationReader.Lookup --exclude-address 406B90
BaseStationReader.Lookup --exclude-callsign TEST123
BaseStationReader.Lookup --list-exclusions
```

These commands update or read the persistent exclusion tables in SQLite. They are administration operations, not transient API lookups.


## Data Import

The import commands populate the persistent local reference database from CSV files. Supplied templates are available in the repository's `data/import` folder.

Every imported row must contain a `Provenance` value matching the source reference of an existing provenance record. Provenance records can be managed through **Reference Data > Provenance** in the integrated UI. An import fails if any referenced provenance record does not exist.

Import related datasets in dependency order:

1. Provenance records
2. Airlines, airports and manufacturers
3. Aircraft models
4. Aircraft and flights

The tool can process these imports together in one invocation because its fixed handler order places manufacturers before models and models before aircraft, and airlines and airports before flights:

```text
BaseStationReader.Lookup \
  --import-airlines /path/to/airlines.csv \
  --import-airports /path/to/airports.csv \
  --import-flights /path/to/flights.csv \
  --import-manufacturers /path/to/manufacturers.csv \
  --import-models /path/to/models.csv \
  --import-aircraft /path/to/aircraft.csv
```

CSV column names are significant. Columns may appear in any order and unrelated extra columns are ignored. Placeholder code values `-`, `(undefined)` and `n/a` are treated as missing where applicable.

> [!IMPORTANT]
> Import only data whose licence and terms permit permanent local storage, transformation and reuse. A provider suitable for transient lookup is not necessarily a permitted source for the persistent reference database.


### Airline Import

```csv
ICAO,IATA,Name,Provenance
BAW,BA,British Airways,LOCAL
```

| Column       | Content                              |
| ------------ | ------------------------------------ |
| `ICAO`       | Airline ICAO code                    |
| `IATA`       | Airline IATA code                    |
| `Name`       | Airline name                         |
| `Provenance` | Existing provenance source reference |

At least one of `ICAO` or `IATA` must be present.


### Airport Import

```csv
IATA,ICAO,Latitude,Longitude,Name,Provenance
LHR,EGLL,51.470020,-0.454295,London Heathrow Airport,LOCAL
```

| Column       | Content                              |
| ------------ | ------------------------------------ |
| `IATA`       | Airport IATA code                    |
| `ICAO`       | Airport ICAO code                    |
| `Latitude`   | Airport latitude in decimal degrees  |
| `Longitude`  | Airport longitude in decimal degrees |
| `Name`       | Airport name                         |
| `Provenance` | Existing provenance source reference |

At least one of `IATA` or `ICAO` must be present.


### Manufacturer Import

```csv
Name,Provenance
Airbus,LOCAL
```

| Column       | Content                              |
| ------------ | ------------------------------------ |
| `Name`       | Manufacturer name                    |
| `Provenance` | Existing provenance source reference |

Duplicate manufacturer names within the input are reduced to one row.


### Aircraft Model Import

```csv
ICAO,IATA,Name,Manufacturer,Provenance
A20N,32N,Airbus A320neo,Airbus,LOCAL
```

| Column         | Content                              |
| -------------- | ------------------------------------ |
| `ICAO`         | Aircraft-model ICAO code             |
| `IATA`         | Aircraft-model IATA code             |
| `Name`         | Model name                           |
| `Manufacturer` | Name of an existing manufacturer     |
| `Provenance`   | Existing provenance source reference |

At least one model code must be present. The manufacturer is matched by name without regard to case. Rows whose manufacturer cannot be resolved are ignored.


### Aircraft Import

```csv
Address,Registration,IATA,ICAO,Manufactured,Provenance
45C86B,OY-RCK,32N,A20N,2019,LOCAL
```

| Column         | Content                              |
| -------------- | ------------------------------------ |
| `Address`      | Aircraft ICAO 24-bit address         |
| `Registration` | Aircraft registration                |
| `IATA`         | Aircraft-model IATA code             |
| `ICAO`         | Aircraft-model ICAO code             |
| `Manufactured` | Optional year of manufacture         |
| `Provenance`   | Existing provenance source reference |

Address and registration are required. At least one model code must be present and must resolve to an existing model; unresolved rows are ignored.


### Flight Import

```csv
Callsign,Flight IATA,Flight ICAO,Origin ICAO,Origin IATA,Destination ICAO,Destination IATA,Airline ICAO,Airline IATA,Provenance
BAW7W,BA7,,EGLL,LHR,KIAD,IAD,BAW,BA,LOCAL
```

| Column                                  | Content                                       |
| --------------------------------------- | --------------------------------------------- |
| `Callsign`                              | ADS-B callsign used for local resolution      |
| `Flight IATA`                           | Flight IATA identifier                        |
| `Flight ICAO`                           | Optional flight ICAO identifier               |
| `Origin ICAO` / `Origin IATA`           | Codes used to resolve the origin airport      |
| `Destination ICAO` / `Destination IATA` | Codes used to resolve the destination airport |
| `Airline ICAO` / `Airline IATA`         | Codes used to resolve the airline             |
| `Provenance`                            | Existing provenance source reference          |

Callsign and Flight IATA are required. Origin, destination and airline must each resolve to an existing local record. When both forms of a relationship code are supplied, the importer tries ICAO first; an invalid supplied ICAO code causes the import to fail rather than falling back to IATA.


## Data Provenance and Retention

Imported reference data and transient API results are deliberately separate:

- Imported CSV data is persistent and is associated with an explicit provenance record.
- API-returned aircraft, flight, schedule and weather data is used only for transient lookup.
- API results are not converted into imports or used to update existing reference records.

The read-only `SIGHTING` view resolves observed aircraft and callsigns against the current local reference data. Editing or removing that reference data can therefore change which historical observations appear as resolved sightings.
