## Overview

- The UI application includes integration with the AirLabs public APIs for aircraft details lookup:

[AirLabs API Documentation](https://airlabs.co/docs/)

- To use the integration, an AirLabs subscription is needed, as this includes an API key needed to acces the AirLabs APIs
- The integration will work with the free subscription, though with restricted monthly usage
- When configured, the APIs are used to look up the following details based on the ICAO 24-bit address:
  - Airline
  - Model IATA and ICAO codes
- The model IATA and ICAO codes are used to look up model and manufacturer details from the local SQLite database
- Airline details and a record mapping the aircraft's ICAO address to the airline, manufacturer and model are stored in the local SQLite database, to improve lookup performance for that address

## Configuration

- The integration is configured via the following keys in the configuration file:

| Section             | Sub-Section    | Purpose                                                                                     |
| ------------------- | -------------- | ------------------------------------------------------------------------------------------- |
| ApplicationSettings | ApiEndpoints   | A list of endpoint definitions, each containing the endpoint type, service and endpoint URL |
| ApplicationSettings | ApiServiceKeys | A list of entries mapping each service to the API key needed to access that service         |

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

- Currently, only the AirLabs APIs are supported

## ApiServiceKey Definitions

- An example key definition for a service is shown below:

```json
{
  "Service": "AirLabs",
  "Key": "put-your-api-key-here"
}
```
