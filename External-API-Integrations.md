## Supported Integrations

| Service     | Endpoint       | Usage                                       | Documentation                                            |
| ----------- | -------------- | ------------------------------------------- | -------------------------------------------------------- |
| AeroDataBox | Flights        | Offline <sup>1</sup>                        | https://aerodatabox.p.rapidapi.com/flights               |
| AeroDataBox | Aircraft       | Offline <sup>1</sup>                        | https://aerodatabox.p.rapidapi.com/aircrafts             |
| AeroDataBox | Schedules      | Departures and Arrivals <sup>3</sup>        | https://aerodatabox.p.rapidapi.com/flights/airports/iata |
| SkyLink     | Airlines       | Offline <sup>2</sup>                        | https://skylink-api.p.rapidapi.com/v2/airlines/search    |
| SkyLink     | METAR          | Current Airport Weather <sup>4</sup>        | https://skylink-api.p.rapidapi.com/v2/weather/metar      |
| SkyLink     | TAF            | Airport Weather Forecast <sup>4</sup>       | https://skylink-api.p.rapidapi.com/v2/weather/metar      |
| CheckWXApi  | METAR          | Current Airport Weather <sup>4</sup>        | https://api.checkwx.com/metar                            |

__Notes:__

1. Offline lookups are performed using the lookup tool, after a tracking session has been completed
2. The SkyLink API integrations rely on the flight number/callsign mapping data to be populated to return flight information
3. Departure and arrival schedules for an airport can be exported using the lookup tool
4. Airport weather endpoints are used to report weather via the lookup tool

## Local-First Strategy

ADS-B Tracker preferentially uses locally stored reference data before making calls to external APIs. This can reduce API usage, improve lookup performance, and allow aircraft or flight information to be identified where suitable local data is already available.

Local reference data may be populated through the application's supported import mechanisms using data obtained from appropriate sources.

> [!IMPORTANT]
> Do not use data obtained from an external API to populate ADS-B Tracker's local reference data or caches, without checking the provider's licence and terms of service to ensure that permanent storage, caching, transformation, or reuse of the returned data is permitted.
>
> An API integration being supported by ADS-B Tracker does not imply that data returned by that service may be retained locally. Where the provider's terms do not permit persistent storage, API responses should be treated as transient and must not be used to populate the local database or other permanent data stores.

## Aircraft Lookup

The aircraft is identified first, using the following logic:

![Aircraft Lookup](https://github.com/davewalker5/ADS-B-BaseStationReader/blob/main/Diagrams/aircraft-lookup.png)

Valid aircraft addresses consist of a string of 6 digits and letters.

Aircraft are considered legitimate targets for lookup if:

- There is an aircraft tracking record with a status that is not "Locked"
- There is a valid callsign
- It has not already been successfully looked up
- It has not reached the limit of lookup attempts

If the aircraft isn't identified, the lookup is abandoned.

Calls to the aircraft APIs can be minimised by populating the local aircraft database.

## Flight Lookup

The local database is preferentially used to identify/create the flight:

![Flight Lookup From Database](https://github.com/davewalker5/ADS-B-BaseStationReader/blob/main/Diagrams/flight-from-database.png)

If the flight is identified locally, this completes the lookup as both the flight and airline can be identified/created from the mapping record.

If not, the API is used to try to identify the flight and gather its properties:

![Flight Lookup via the API](https://github.com/davewalker5/ADS-B-BaseStationReader/blob/main/Diagrams/flight-from-api.png)

If the flight still isn't identifed, the lookup is abandoned.

Calls to the flight APIs can be minimised by populating the local flight/callsign mapping database. Note, also, that the SkyLink integration doesn't include the flight API and so relies entirely on the local flight number/callsign mapping tables for flight lookup.

## Airline Lookup

Once the flight properties have been gathered from the API, the local database is preferentially used to identify/create the airline:

![Airline Lookup From Database](https://github.com/davewalker5/ADS-B-BaseStationReader/blob/main/Diagrams/airline-from-database.png)

If the airline is identified locally, there is now sufficient information to save the flight, associating it with that airline.

If not, the API is used to try to identify the airline and gather its properties. If it's identified, the airline is saved to the database. If not, the lookup is abandoned.

## Configuration

### Application Settings

- The integrations are configured via the following keys in the lookup tool configuration file:

| Section             | Sub-Section  | Purpose                                                                                          |
| ------------------- | ------------ | ------------------------------------------------------------------------------------------------ |
| ApplicationSettings | FlightApi    | Name of the service to use for flight lookup, a member of the ApiServiceType enumeration         |
| ApplicationSettings | WeatherApi   | Name of the service to use for METAR and TAF reports, a member of the ApiServiceType enumeration |
| ApplicationSettings | ApiEndpoints | A list of endpoint definitions, each containing the endpoint type, service and endpoint URL      |
| ApplicationSettings | ApiServices  | A list of API service definitions                                                                |

### Service and Endpoint Definitions

- An example service definition is shown below:

```json
{
  "Service": "AeroDataBox",
  "RateLimit": 15,
  "Key": "put-your-api-key-here",
  "ApiEndpoints": [
    {
      "EndpointType": "Aircraft",
      "Url": "https://aerodatabox.p.rapidapi.com/aircrafts"
    },
    {
      "EndpointType": "Flights",
      "Url": "https://aerodatabox.p.rapidapi.com/flights"
    },
    {
      "EndpointType": "Schedules",
      "Url": "https://aerodatabox.p.rapidapi.com/flights/airports/iata"
    }
  ]
}
```

- The rate limit is the maximum number of calls per minute
- Possible values for the endpoint type are:

| Type      | Description                                                                                 |
| --------- | ------------------------------------------------------------------------------------------- |
| Aircraft  | Endpoint used to retrieve aircraft details given a 24-bit ICAO address                      |
| Flights   | Endpoint used to retrieve historical flight details given the aircrafts 24-bit ICAO address |
| Schedules | Endpoint used to retrieve schedule information for an airport and date range                |
| METAR     | Endpoint used to retrieve the current weather report for an airport                         |
| TAF       | Endpoint used to retrieve the weather forecast for an airport                               |
