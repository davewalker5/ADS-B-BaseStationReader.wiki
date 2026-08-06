## Supported Integrations

External API features are transient lookup and enrichment operations. They are available through the command-line Lookup Tool and, where the corresponding workflow is exposed, through the integrated UI.

| Service     | Endpoint  | Usage                                   | Documentation                                            |
| ----------- | --------- | --------------------------------------- | -------------------------------------------------------- |
| AeroDataBox | Flights   | Transient aircraft and flight lookup    | https://aerodatabox.p.rapidapi.com/flights               |
| AeroDataBox | Aircraft  | Transient aircraft lookup               | https://aerodatabox.p.rapidapi.com/aircrafts             |
| AeroDataBox | Schedules | Transient departures and arrivals       | https://aerodatabox.p.rapidapi.com/flights/airports/iata |
| AirLabs     | Flights   | Transient aircraft and flight lookup    | https://airlabs.co/docs/flights                          |
| AirLabs     | Aircraft  | Transient aircraft lookup               | https://airlabs.co/docs/fleets                           |
| AirLabs     | Airlines  | Supporting transient airline enrichment | https://airlabs.co/docs/airlines                         |
| SkyLink     | Aircraft  | Transient aircraft lookup               | https://skylink-api.p.rapidapi.com/adsb/aircraft         |
| SkyLink     | Airlines  | Supporting transient airline enrichment | https://skylink-api.p.rapidapi.com/airlines/search       |
| SkyLink     | METAR     | Transient current airport weather       | https://skylink-api.p.rapidapi.com/weather/metar         |
| SkyLink     | TAF       | Transient airport weather forecast      | https://skylink-api.p.rapidapi.com/weather/taf           |
| CheckWXApi  | METAR     | Transient current airport weather       | https://api.checkwx.com/metar                            |

**Notes:**

1. Aircraft and flight lookup is local-first. It can be run from the command-line Lookup Tool or from **Lookup > Aircraft and Flights** in the integrated UI; it is not restricted to completed tracking sessions.
2. Some flight lookups rely on locally stored flight number/callsign mappings where these are required to identify a flight or supporting airline.
3. Departure and arrival schedules are presented transiently by the Lookup Tool and the integrated UI. Schedule data returned by an API is not persisted.
4. Airport weather is available through the Lookup Tool and **Lookup > Weather** in the integrated UI. Weather data returned by an API is not persisted.


## Transient Lookup Surfaces

The term **transient lookup** describes how API-returned business data is used, not whether the lookup is performed inside or outside the main UI.

- The **Lookup Tool** performs transient lookups from the command line. This is useful for scripts, terminal-based workflows and lookup outside Tracker Hub.
- The **integrated UI** exposes transient aircraft, flight, schedule and weather workflows under **Lookup**. These can be used directly or opened with context from live tracking and other UI pages.

Neither surface uses API responses to populate or update the persistent reference database. The integrated UI may retain successful responses temporarily in bounded Tracker Hub process-memory caches to reduce repeated requests. Aircraft and flight results expire after one hour, schedules after 15 minutes, and weather after five minutes. All entries are lost when Tracker Hub exits. The Lookup Tool normally retains a response only for the lifetime of its current operation.

## Local-First Strategy

ADS-B BaseStation Reader preferentially uses locally stored reference data before making calls to external APIs.

This can:

- Reduce API usage
- Improve lookup performance
- Allow aircraft and flights to be identified without dependence on an external service
- Provide a persistent body of reference data whose provenance and permitted use are known

Local reference data may be populated through the application's supported import mechanisms using data obtained from appropriate sources.

External APIs act only as fallback lookup sources where the required information is not available locally. Business data returned by an external API is held transiently in memory for the current operation or the UI cache lifetime. It is not written to the local reference database or used to populate a persistent cache.

> [!IMPORTANT]
> Do not use data obtained from an external API to populate ADS-B BaseStation Reader's local reference data or caches without first checking the provider's licence and terms of service to ensure that permanent storage, caching, transformation, or reuse of the returned data is permitted.
>
> An API integration being supported by ADS-B BaseStation Reader does not imply that data returned by that service may be retained locally. Unless the applicable licence and terms explicitly permit persistent use, API-returned business data should be treated as transient and must not be used to populate the local database or other permanent data stores.

## Aircraft Lookup

Aircraft lookup begins with the aircraft's 24-bit ICAO address.

The local aircraft database is checked first.

If a matching aircraft is found locally, the stored reference data is used to identify the aircraft.

If the aircraft is not found locally and a configured external API supports aircraft lookup, the API may be queried to obtain aircraft details for the current lookup.

Any aircraft object constructed from an API response is transient:

- It exists only for the current lookup operation or the bounded lifetime of an integrated-UI memory-cache entry
- Its API-returned properties are not written to the aircraft reference tables
- It is discarded when the operation completes or its memory-cache entry expires

This allows external APIs to supplement a lookup without using their responses to build or extend the local reference database.

Calls to aircraft APIs can therefore be reduced by populating the local aircraft database from sources whose terms permit the data to be retained and reused.

## Flight Lookup

Flight lookup follows the same local-first strategy.

The local database and flight number/callsign mappings are checked first to determine whether the flight can be identified without an external API call.

Where sufficient local data exists, it is used directly for the lookup.

If the flight cannot be identified locally and the configured service supports flight lookup, an external API may be queried.

Any flight information returned by the API is used only to construct a transient in-memory representation of the flight for the current lookup or UI cache lifetime.

API-returned flight data is not:

- Added to the local flight reference tables
- Used to populate or update flight number/callsign mappings
- Cached persistently for future lookups

Calls to external flight APIs can be minimised by populating the local flight number/callsign mapping database from appropriately licensed sources.

Some integrations may depend on locally stored mappings in order to translate an ADS-B callsign into the flight identifier required by the external API.

## Airline Lookup

Airline information also follows the local-first strategy.

Where a flight can be associated with an airline using locally stored reference data, that information is used preferentially.

If airline details are required for the current lookup and are not available locally, an external API may be queried where supported.

Any airline object constructed from an API response is transient and is used only for the current lookup or UI cache lifetime. API-returned airline details are not written to the local airline reference table.

Persistent airline reference data should instead be populated through the supported import mechanisms using data from sources whose licence and terms permit local storage and reuse.

## API Data Persistence

ADS-B BaseStation Reader distinguishes between:

- **Locally managed reference data**, which may be stored persistently
- **API-returned business data**, which is treated as transient and is not persisted by ADS-B BaseStation Reader

Locally managed reference data includes information imported through the application's supported import mechanisms, subject to the licence and terms governing the original source.

API-returned aircraft, flight, airline, schedule, and similar business data is not persisted by ADS-B BaseStation Reader.

The application may parse an API response and construct domain objects in memory so that the information can be used during the current operation or retained temporarily by the integrated UI's process-memory cache. These objects do not become part of the persistent reference database solely because they were returned successfully by an API.

This separation allows ADS-B BaseStation Reader to benefit from external lookup services without treating those services as sources for building a permanent local cache.

## Configuration

### Application Settings

The integrations are configured in the `ApplicationSettings` section of the Lookup Tool and Tracker Hub configuration files. Both surfaces use the service and endpoint definitions. The Lookup Tool also supports default-service settings; the integrated UI presents the configured services applicable to each lookup.

| Section             | Sub-Section | Surface     | Purpose                                                                                                   |
| ------------------- | ----------- | ----------- | --------------------------------------------------------------------------------------------------------- |
| ApplicationSettings | AircraftApi | Lookup Tool | Default service for transient aircraft lookup                                                             |
| ApplicationSettings | FlightApi   | Lookup Tool | Default service for transient flight lookup                                                               |
| ApplicationSettings | WeatherApi  | Lookup Tool | Default service for METAR and TAF lookup                                                                  |
| ApplicationSettings | ApiServices | Both        | API service definitions, including credentials, rate limits and the endpoint definitions for each service |

### Service and Endpoint Definitions

An example service definition is:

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

The rate limit is the maximum number of calls permitted per minute for the configured service.

Possible endpoint types are:

| Type      | Description                                                                         |
| --------- | ----------------------------------------------------------------------------------- |
| Aircraft  | Retrieve aircraft details given a 24-bit ICAO address                               |
| Flights   | Retrieve flight details using the identifiers supported by the configured provider  |
| Airlines  | Retrieve supporting airline details using the identifiers supported by the provider |
| Schedules | Retrieve transient schedule information for an airport and date/time range          |
| METAR     | Retrieve the current weather report for an airport                                  |
| TAF       | Retrieve the weather forecast for an airport                                        |

The availability and permitted use of data returned by each endpoint are governed by the terms and licence of the corresponding provider.
