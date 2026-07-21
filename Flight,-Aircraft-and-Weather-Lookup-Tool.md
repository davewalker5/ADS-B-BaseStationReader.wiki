## Overview

The project includes a command line lookup tool that can be used to:

- Look up active flights and aircraft given an aircraft 24-bit ICAO address
- Look up details for historical flights and aircraft given an aircraft 24-bit ICAO address
- Import airline details into the database
- Import manufacturer details into the database
- Import model details into the database

## Application Settings file

The lookup tool application settings file contains the following keys:

| Section             | Key                 | Purpose                                                                                                       |
| ------------------- | ------------------- | ------------------------------------------------------------------------------------------------------------- |
| ApplicationSettings | LogFile             | Path and name of the log file. If this is blank, no log file is created                                       |
| ApplicationSettings | MinimumLogLevel     | Minimum message severity to log (Debug, Info, Warning or Error)                                               |
| ApplicationSettings | CreateSightings     | Set to true to create sightings relating flights and aircraft when a lookup is completed                      |
| ApplicationSettings | FlightApi           | Specify the name of the API to use for flight and aircraft lookup - see the external API integration sections |
| ApplicationSettings | WeatherApi          | Specify the name of the API to use for weather lookups - see the external API integration sections            |
| ApplicationSettings | MaximumLookups      | Maximum number of lookup attempts per tracked aircraft                                                        |
| ApplicationSettings | ReceiverLatitude    | Receiver latitude, used in "flights in range" export                                                          |
| ApplicationSettings | ReceiverLongitude   | Receiver longitude, used in "flights in range" export                                                         |
| ApplicationSettings | ScheduleStartTime   | Start time for the time window for airport schedule download, in HH:MM format using the 24-hour clock         |
| ApplicationSettings | ScheduleEndTime     | Finish time for the time window for airport schedule download, in HH:MM format using the 24-hour clock        |
| ApplicationSettings | ApiEndpoints        | A list of API endpoint definitions - see the section on External API Integration                              |
| ApplicationSettings | ApiServices         | A list of API service definitions - see the section on External API Integration                               |
| ConnectionStrings   | BaseStationReaderDB | SQLite connection string for the database                                                                     |

## Command Line Options

The lookup tool supports the following command line options:

| Option                 | Short Form | Description                                                                        |
| ---------------------- | ---------- | ---------------------------------------------------------------------------------- |
| --help                 | -h         | Show command line help                                                             |
| --exclude-address      | -exa       | Add an aircraft address to the excluded addresses list                             |
| --exclude-callsign     | -exc       | Add a callsign to the excluded callsigns list                                      |
| --aircraft-lookup      | -al        | Lookup all tracked aircraft that have not already been looked up                   |
| --arrival              | -ar        | Specify a comma-separated list of arrival airport ICAO/IATA codes                  |
| --create-sightings     | -cs        | If true, create sightings relating flights and aircraft when a lookup is completed |
| --departure            | -d         | Specify a comma-separated list of departure airport ICAO/IATA codes                |
| --airport-schedule     | -as        | Look up and tabulate schedule information for an airport                           |
| --flight-api           | -fapi      | Specify the name of an API to use for flight lookups                               |
| --import-aircraft      | -imac      | Import a set of aircraft definitions from a CSV file                               |
| --import-airlines      | -ia        | Import a set of airline definitions from a CSV file                                |
| --import-mappings      | -im        | Import a set of callsign/flight IATA code mappings from a CSV file                 |
| --import-manufacturers | -ima       | Import a set of manufacturer definitions from a CSV file                           |
| --import-models        | -imo       | Import a set of model definitions from a CSV file                                  |
| --list-exclusions      | -lex       | List the excluded aircraft addresses and callsigns                                 |
| --log-file             | -l         | Log file path and name                                                             |
| --metar                | -m         | Lookup the current weather for a given airport ICAO code                           |
| --log-level            | -ll        | Minimum logging level (Debug, Info, Warning or Error)                              |
| --latitude             | -la        | Receiver latitude                                                                  |
| --longitude            | -lo        | Receiver latitude                                                                  |
| --taf                  | -t         | Lookup the weather forecast for a given airport ICAO code                          |
| --weather-api          | -wapi      | Specify the name of an API to use for weather lookups                              |

## Data Import

Pre-populating the tracking database with airline, manufacturer, model and aircraft details and generating and importing flight number/callsign mappings will reduce the number of API calls made during lookups, as the local database takes precedence.

> [!IMPORTANT]
> Do not use data obtained from an external API to populate ADS-B BaseStation Reader's local reference data or caches, without checking the provider's licence and terms of service to ensure that permanent storage, caching, transformation, or reuse of the returned data is permitted.
>
> The presence of an import, lookup, or storage feature in ADS-B BaseStation Reader does not imply that data from any particular source may legally be retained, transformed, redistributed, or reused. Users are responsible for ensuring that their use of source data complies with the applicable terms.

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
