## Overview

- The tracking application includes integration with the SkyLink public APIs:

[SkyLink API Documentation](https://rapidapi.com/skylink-api-skylink-api-default/api/skylink-api)

- The APIs are used for **live** flight and aircraft lookup in the tracking application
- They're also used for **historical** flight and aircraft lookup via the lookup tool
- To use the integration, a SkyLink subscription is needed, as this includes an API key needed to acces the APIs
- The integration will work with the free subscription, though with restricted monthly usage

> [!NOTE]
> On low-powered hardware it is not recommended to enable live lookup - in such cases, historical lookup is recommended instead

## Strategy

- Flight, airline, aircraft, model and manufacturer details are all stored in the tracking database
- Airline, aircraft, model and manufacturer details will preferentially be retrieved from the database
- The application only resorts to using the API to retrieve those details if they're not stored locally
- Flight details are always retrieved via the API, to account for changes in operator details, and then stored in the tracking database
- The flight number lookup table must contain an entry relating a flight callsign to the IATA flight number (see the section on "Flight Number Mappings")
- The following SkyLink APIs are used:

| API                     | URL                                                   |
| ----------------------- | ----------------------------------------------------- |
| ADS-B Aircraft Tracking | https://skylink-api.p.rapidapi.com/v2/adsb/aircraft   |
| Flight Status           | https://skylink-api.p.rapidapi.com/v2/flight_status   |
| Airlines                | https://skylink-api.p.rapidapi.com/v2/airlines/search |

- The number of calls to the APIs can be reduced by pre-creating tracking database entries for airlines, aircraft, models and manufacturers

## Configuration

- The integration is configured via the following keys in the configuration file:

| Section             | Sub-Section  | Purpose                                                                                     |
| ------------------- | ------------ | ------------------------------------------------------------------------------------------- |
| ApplicationSettings | LiveApi      | Member of the ApiServiceType enumeration - to use SkyLink, set this to "SkyLink"            |
| ApplicationSettings | ApiEndpoints | A list of endpoint definitions, each containing the endpoint type, service and endpoint URL |
| ApplicationSettings | ApiServices  | A list of API service definitions                                                           |

## ApiEndpoint Definitions

- An example API endpoint definition is shown below:

```json
{
    "EndpointType": "Aircraft",
    "Service": "SkyLink",
    "Url": "https://skylink-api.p.rapidapi.com/v2/adsb/aircraft"
}
```

- Possible values for the endpoint type are:

| Type              | Description                                                                                 |
| ----------------- | ------------------------------------------------------------------------------------------- |
| Airlines          | Endpoint used to retrieve airline details given an airline IATA/ICAO code                   |
| Aircraft          | Endpoint used to retrieve aircraft details given a 24-bit ICAO address                      |
| ActiveFlights     | Endpoint used to retrieve active flight details given the aircrafts 24-bit ICAO address     |
| HistoricalFlights | Endpoint used to retrieve historical flight details given the aircrafts 24-bit ICAO address |

## ApiService Definitions

- An example key definition for a service is shown below:

```json
{
  "Service": "SkyLink",
  "RateLimit": 16,
  "Key": "put-your-api-key-here"
}
```

The rate limit is the maximum number of calls per minute.
