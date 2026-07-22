## Overview

The project includes a command-line Lookup Tool that can be used to:

- Resolve aircraft addresses into aircraft registration and type details
- Resolve flight callsigns into flight IATA, origin and destination airports and airlines
- Look up and display airport schedules and weather information

Aircraft and flight lookups preferentially use local reference data for resolution before falling back to API service calls.

Business data returned by external APIs is treated as transient and is not persisted to the local reference database.

## Application Settings file

The lookup tool application settings file contains the following keys:

| Section             | Key                 | Purpose                                                                                                               |
| ------------------- | ------------------- | --------------------------------------------------------------------------------------------------------------------- |
| ApplicationSettings | LogFile             | Path and name of the log file. If this is blank, no log file is created                                               |
| ApplicationSettings | MinimumLogLevel     | Minimum message severity to log (Debug, Info, Warning or Error)                                                       |
| ApplicationSettings | CreateSightings     | Set to true to create sightings when tracked aircraft and flights are successfully resolved from local reference data |
| ApplicationSettings | AircraftApi         | Specify the external service used for transient aircraft lookups                                                      |
| ApplicationSettings | FlightApi           | Specify the external service used for transient flight lookups                                                        |
| ApplicationSettings | WeatherApi          | Specify the name of the API to use for weather lookups - see the external API integration sections                    |
| ApplicationSettings | ReceiverLatitude    | Receiver latitude, used in "flights in range" export                                                                  |
| ApplicationSettings | ReceiverLongitude   | Receiver longitude, used in "flights in range" export                                                                 |
| ApplicationSettings | ScheduleStartTime   | Start time for the airport schedule query window, in HH:MM format using the 24-hour clock                             |
| ApplicationSettings | ScheduleEndTime     | Finish time for the airport schedule query window, in HH:MM format using the 24-hour clock                            |
| ApplicationSettings | ApiEndpoints        | A list of API endpoint definitions - see the section on External API Integration                                      |
| ApplicationSettings | ApiServices         | A list of API service definitions - see the section on External API Integration                                       |
| ConnectionStrings   | BaseStationReaderDB | SQLite connection string for the database                                                                             |

## Command Line Options

The lookup tool supports the following command line options:

| Option                 | Short Form | Description                                                                  |
| ---------------------- | ---------- | ---------------------------------------------------------------------------- |
| --aircraft             | -a         | Look up and tabulate an aircraft using its ICAO address                      |
| --aircraft-api         | -aapi      | Specify the external service used for transient aircraft lookups             |
| --airport-schedule     | -as        | Look up and tabulate schedule information for an airport                     |
| --create-sightings     | -cs        | Create sightings for tracked aircraft and flights using local reference data |
| --exclude-address      | -exa       | Add an aircraft address to the excluded addresses list                       |
| --exclude-callsign     | -exc       | Add a callsign to the excluded callsigns list                                |
| --flight               | -f         | Look up and tabulate a flight using its callsign                             |
| --flight-api           | -fapi      | Specify the external service used for transient flight lookups               |
| --help                 | -h         | Show command line help                                                       |
| --import-aircraft      | -imac      | Import a set of aircraft definitions from a CSV file                         |
| --import-airlines      | -ia        | Import a set of airline definitions from a CSV file                          |
| --import-manufacturers | -ima       | Import a set of manufacturer definitions from a CSV file                     |
| --import-mappings      | -im        | Import a set of callsign/flight IATA code mappings from a CSV file           |
| --import-models        | -imo       | Import a set of model definitions from a CSV file                            |
| --latitude             | -la        | Receiver latitude                                                            |
| --list-exclusions      | -lex       | List the excluded aircraft addresses and callsigns                           |
| --log-file             | -l         | Log file path and name                                                       |
| --log-level            | -ll        | Minimum logging level (Debug, Info, Warning or Error)                        |
| --longitude            | -lo        | Receiver longitude                                                           |
| --metar                | -m         | Look up the current weather for a given airport ICAO code                    |
| --taf                  | -t         | Look up the weather forecast for a given airport ICAO code                   |
| --weather-api          | -wapi      | Specify the external service used for weather lookups                        |

## Data Import

The local reference database can be populated with airline, manufacturer, aircraft model, aircraft, and flight number/callsign mapping data using the supported CSV import mechanisms.

Locally stored reference data is used preferentially when resolving tracked aircraft and flights. External API responses are treated as transient and are not used to populate or update the local reference database.

> [!IMPORTANT]
> Do not use data obtained from an external API to populate ADS-B BaseStation Reader's local reference data or caches without checking the provider's licence and terms of service to ensure that permanent storage, caching, transformation, or reuse of the returned data is permitted.
>
> The presence of an import, lookup, or storage feature in ADS-B BaseStation Reader does not imply that data from any particular source may legally be retained, transformed, redistributed, or reused. Users are responsible for ensuring that their use of source data complies with the applicable terms.

### Prefer Data That Can Be Retained Indefinitely

For persistent enrichment data, avoid sources whose terms make continued storage dependent on an active subscription or impose a limited retention period, such as requiring cached data to be deleted after a fixed number of days.

ADS-B BaseStation Reader may use enrichment data to identify aircraft and flights and to support permanent historical `SIGHTING` records. If the underlying enrichment data later has to be deleted, those historical records may lose part of the reference data on which their identification depends and may require related data to be removed or reconsidered.

For this reason, persistent imports should preferably use sources whose licence or terms explicitly permit indefinite local retention and reuse.

Sources with temporary caching or subscription-dependent retention may still be suitable for transient lookup, provided their terms permit that use, but should generally not be used to populate the persistent reference-data model.

### Airline File Format

The following illustrates the format for airline import:

```
ICAO,IATA,Name,Active
BAW,BA,British Airways,Y
```

The columns are:

| Column Name | Content                   |
| ----------- | ------------------------- |
| Name        | Name of the airline       |
| ICAO        | ICAO code for the airline |
| IATA        | IATA code for the airline |
| Active      | Must be set to Y          |

The columns may be in any order and the file can contain other columns, that will be ignored, but there should be no column name clashes and the names of the columns containing airline data should be as shown.

### Manufacturer Import


The following illustrates the format for manufacturer import:

```
Name
Airbus
```

The columns are:

| Column Name | Content                  |
| ----------- | ------------------------ |
| Name        | Name of the manufacturer |

The file can contain other columns, that will be ignored, but there should be no column name clashes and the names of the columns containing manufacturer data should be as shown.

### Aircraft Model Import

The following illustrates the format for aircraft model import:

```
Name,ICAO,IATA,Manufacturer
Airbus A320neo,A20N,32N,Airbus
```

The columns are:

| Column Name  | Content                  |
| ------------ | ------------------------ |
| ICAO         | ICAO code for the model  |
| IATA         | IATA code for the model  |
| Name         | Name of the model        |
| Manufacturer | Name of the manufacturer |

The columns may be in any order and the file can contain other columns, that will be ignored, but there should be no column name clashes and the names of the columns containing aircraft model data should be as shown.

> [!NOTE]
> For a model to be successfully imported, there must be a pre-existing manufacturer record with the name set to that in the model import CSV file. Any entries for which this is not the case will be ignored.

### Aircraft Details Import

The following illustrates the format for aircraft import:

```
Address,Registration,IATA,ICAO,Manufactured
45C86B,OY-RCK,32N,A20N,2019
```

The columns are:

| Column Name  | Content                              |
| ------------ | ------------------------------------ |
| Address      | 24-bit ICAO address for the aircraft |
| Registration | Aircraft registration                |
| IATA         | Aircraft model IATA code             |
| ICAO         | Aircraft model ICAO code             |
| Manufactured | Year of manufacture                  |

The columns may be in any order and the file can contain other columns, that will be ignored, but there should be no column name clashes and the names of the columns containing aircraft model data should be as shown. The year of manufacture may be left blank if not known and only one of model IATA or ICAO code are sufficient to identify the model.

> [!NOTE]
> For an aircraft to be successfully imported, there must be a pre-existing model record with either the IATA code, ICAO code or both set to the values in the aircraft import CSV file. Any entries for which this is not the case will be ignored.
