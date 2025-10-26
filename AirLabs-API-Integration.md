## Overview

- The tracking application includes integration with the AirLabs public APIs:

[AirLabs API Documentation](https://airlabs.co/docs/)

- The APIs are used for **live** flight and aircraft lookup
- It's supported in both the tracking application and the lookup tool
- To use the integration, an AirLabs subscription is needed, as this includes an API key needed to acces the AirLabs APIs
- The integration will work with the free subscription, though with restricted monthly usage

> [!NOTE]
> On low-powered hardware it is not recommended to enable live lookup - in such cases, historical lookup is recommended instead

## Strategy

- Flight, airline, aircraft, model and manufacturer details are all stored in the tracking database
- Airline, aircraft, model and manufacturer details will preferentially be retrieved from the database
- The application only resorts to using the API to retrieve those details if they're not stored locally
- Flight details are always retrieved via the API, to account for changes in operator details, and then stored in the tracking database
- The following AirLabs APIs are used:

| API            | URL                              |
| -------------- | -------------------------------- |
| Active flights | https://airlabs.co/docs/flights  |
| Fleets         | https://airlabs.co/docs/fleets   |
| Airlines       | https://airlabs.co/docs/airlines |

- The number of calls to the AirLabs APIs can be reduced by pre-creating tracking database entries for airlines, aircraft, models and manufacturers

## Configuration

- The integration is configured via the following keys in the configuration file:

| Section             | Sub-Section  | Purpose                                                                                     |
| ------------------- | ------------ | ------------------------------------------------------------------------------------------- |
| ApplicationSettings | LiveApi      | Member of the ApiServiceType enumeration - to use AirLabs, set this to "AirLabs"            |
| ApplicationSettings | ApiEndpoints | A list of endpoint definitions, each containing the endpoint type, service and endpoint URL |
| ApplicationSettings | ApiServices  | A list of API service definitions                                                           |

## ApiEndpoint Definitions

- An example API endpoint definition is shown below:

```json
{
  "EndpointType": "Airlines",
  "Service": "AirLabs",
  "Url": "https://airlabs.co/api/v9/airlines"
}
```

- Possible values for the endpoint type are:

| Type          | Description                                                                             |
| ------------- | --------------------------------------------------------------------------------------- |
| Airlines      | Endpoint used to retrieve airline details given an airline IATA/ICAO code               |
| Aircraft      | Endpoint used to retrieve aircraft details given a 24-bit ICAO address                  |
| ActiveFlights | Endpoint used to retrieve active flight details given the aircrafts 24-bit ICAO address |

## ApiService Definitions

- An example key definition for a service is shown below:

```json
{
  "Service": "AirLabs",
  "RateLimit": 0,
  "Key": "put-your-api-key-here"
}
```

The rate limit is the maximum number of calls per minute.
