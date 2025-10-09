## Overview

- The lookup tool includes integration with the AeroDataBox public APIs:

[AeroDataBox API Documentation](https://rapidapi.com/aedbx-aedbx/api/aerodatabox)

- The APIs are used for **historic** flight and aircraft lookup and to pull JSON-format schedule files suitable for populating the flight/callsign mapping table (see the "Flight Number Mappings" section)
- It's supported in the lookup tool but not the live tracking application
- There is a delay between the live flight time and flight data appearing in the AeroDataBox data set
- To use the integration, an AeroDataBox subscription is needed, as this includes an API key needed to acces the AirLabs APIs
- The subscription that has been used in the integration is via RapidAPI

## Strategy

- Flight, airline, aircraft, model and manufacturer details are all stored in the tracking database
- Airline, aircraft, model and manufacturer details will preferentially be retrieved from the database
- The application only resorts to using the API to retrieve those details if they're not stored locally
- Flight details are always retrieved via the API, to account for changes in operator details, and then stored in the tracking database
- The following AeroDataBox APIs are used:

| API      | URL                                          |
| -------- | -------------------------------------------- |
| Flights  | https://aerodatabox.p.rapidapi.com/flights   |
| Aircraft | https://aerodatabox.p.rapidapi.com/aircrafts |

- The number of calls to the AeroDataBox APIs can be reduced by pre-creating tracking database entries for airlines, aircraft, models and manufacturers

## Configuration

- The integration is configured via the following keys in the configuration file:

| Section             | Sub-Section   | Purpose                                                                                     |
| ------------------- | ------------- | ------------------------------------------------------------------------------------------- |
| ApplicationSettings | HistoricalApi | Member of the ApiServiceType enumeration - to use AeroDataBox, set this to "AeroDataBox"    |
| ApplicationSettings | ApiEndpoints  | A list of endpoint definitions, each containing the endpoint type, service and endpoint URL |
| ApplicationSettings | ApiServices   | A list of API service definitions                                                           |

## ApiEndpoint Definitions

- An example API endpoint definition is shown below:

```json
{
  "EndpointType": "Aircraft",
  "Service": "AeroDataBox",
  "Url": "https://aerodatabox.p.rapidapi.com/aircrafts"
}
```

- Possible values for the endpoint type are:

| Type              | Description                                                                                 |
| ----------------- | ------------------------------------------------------------------------------------------- |
| Aircraft          | Endpoint used to retrieve aircraft details given a 24-bit ICAO address                      |
| HistoricalFlights | Endpoint used to retrieve historical flight details given the aircrafts 24-bit ICAO address |
| Schedules         | Endpoint used to retrieve schedule information for an airport and date range                |

## ApiService Definitions

- An example service definition for a service is shown below:

```json
{
  "Service": "AeroDataBox",
  "RateLimit": 15,
  "Key": "put-your-api-key-here"
}
```

The rate limit is the maximum number of calls per minute.
