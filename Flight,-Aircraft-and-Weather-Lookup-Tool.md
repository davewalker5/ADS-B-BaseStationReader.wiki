## Overview

The project includes a command line lookup tool that can be used to:

- Look up active flights and aircraft given an aircraft 24-bit ICAO address
- Look up details for historical flights and aircraft given an aircraft 24-bit ICAO address
- Import airline details into the database
- Import manufacturer details into the database
- Import model details into the database

## Application Settings file

The lookup tool application settings file contains the following keys:

| Section             | Key               | Purpose                                                                                                                  |
| ------------------- | ----------------- | ------------------------------------------------------------------------------------------------------------------------ |
| ApplicationSettings | LogFile           | Path and name of the log file. If this is blank, no log file is created                                                  |
| ApplicationSettings | MinimumLogLevel   | Minimum message severity to log (Debug, Info, Warning or Error)                                                          |
| ApplicationSettings | CreateSightings   | Set to true to create sightings relating flights and aircraft when a lookup is completed                                 |
| ApplicationSettings | LiveApi           | Specify the name of the live API to use for flight and aircraft lookup - see the external API integration sections       |
| ApplicationSettings | HistoricalApi     | Specify the name of the API to use for historical flight and aircraft lookup - see the external API integration sections |
| ApplicationSettings | WeatherApi        | Specify the name of the API to use for weather lookups - see the external API integration sections                       |
| ApplicationSettings | ReceiverLatitude  | Receiver latitude, used in "flights in range" export                                                                     |
| ApplicationSettings | ReceiverLongitude | Receiver longitude, used in "flights in range" export                                                                    |
| ApplicationSettings | ScheduleStartTime | Start time for the time window for airport schedule download, in HH:MM format using the 24-hour clock                    |
| ApplicationSettings | ScheduleStartEnd  | Finish time for the time window for airport schedule download, in HH:MM format using the 24-hour clock                   |
| ApplicationSettings | ApiEndpoints      | A list of API endpoint definitions - see the section on External API Integration                                         |
| ApplicationSettings | ApiServices       | A list of API service definitions - see the section on External API Integration                                          |

## Command Line Options

The lookup tool supports the following command line options:

| Option                 | Short Form | Purpose                                                                                                            |
| ---------------------- | ---------- | ------------------------------------------------------------------------------------------------------------------ |
| --import-airlines      | -ia        | Import a set of airline details from a CSV file                                                                    |
| --import-manufacturers | -ima       | Import a set of manufacturer details from a CSV file                                                               |
| --import-models        | -imo       | Import a set of aircraft model details from a CSV file                                                             |
| --import-aircraft      | -imac      | Import a set of aircraft details from a CSV file                                                                   |
| --address              | -a         | Specify a 24-bit ICAO aircraft address to use to look up active flights, airlines and aircraft                     |
| --create-sightings     | -cs        | If true, create sightings relating flights and aircraft when a lookup is completed                                 |
| --live-api             | --lapi     | Specify the name of the live API to use for flight and aircraft lookup - see the external API integration sections |
| --departure            | -d         | Specify a comma-separated list of departure airport ICAO codes for filtering filter flight lookup results          |
| --arrival              | -ar        | Specify a comma-separated list of arrival airport ICAO codes for filtering flight lookup results                   |
| --latitude             | -la        | Receiver latitude, used in "flights in range" export                                                               |
| --longitude            | -lo        | Receiver longitude, used in "flights in range" export                                                              |
| --historical-lookup    | -hl        | Lookup all tracked aircraft that have not already been looked up                                                   |
| --metar                | -m         | Lookup the current weather for a given airport ICAO code                                                           |
| --taf                  | -t         | Lookup the weather forecast for a given airport ICAO code                                                          |
| --weather-api          | -wapi      | Specify the name of an API to use for weather lookups                                                              |
| --import-mappings      | -im        | Import a set of callsign/flight number mappings from a CSV file                                                    |
| --exclude              | -ex        | Add a 24-bit ICAO aircraft address to the excluded addresses list                                                  |
| --list-exclusions      | -lex       | List the excluded aircraft addresses                                                                               |

## Data Import

Pre-populating the tracking database with airline details is likely to reduce the number of calls made to external APIs for airline lookup, as details stored locally are used preferentially.

Pre-populating the aircraft model and manufacturer details is likely to reduce the time taken to write a new aircraft record to the database and means the model and manufacturer names can be tailored to suit.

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
