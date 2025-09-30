## Overview

- The tracking application includes integration with the CheckWX API:

[CheckWX API](https://www.checkwxapi.com)

- The API is used for live airport weather reports, using the following endpoint:

| API   | URL                           |
| ----- | ----------------------------- |
| METAR | https://api.checkwx.com/metar |

- To use the integration, a CheckWX subscription is needed, as this includes an API key needed to acces the APIs
- The integration will work with the free subscription
- The following CheckWX APIs are used:

## Configuration

- The integration is configured via the following keys in the configuration file:

| Section             | Sub-Section  | Purpose                                                                                     |
| ------------------- | ------------ | ------------------------------------------------------------------------------------------- |
| ApplicationSettings | ApiEndpoints | A list of endpoint definitions, each containing the endpoint type, service and endpoint URL |
| ApplicationSettings | ApiServices  | A list of API service definitions                                                           |

## ApiEndpoint Definitions

- An example API endpoint definition is shown below:

```json
{
  "EndpointType": "METAR",
  "Service": "CheckWXApi",
  "Url": "https://api.checkwx.com/metar"
}
```

- Possible values for the endpoint type are:

| Type  | Description                                                       |
| ----- | ----------------------------------------------------------------- |
| METAR | Endpoint used to retrieve live weather information for an airport |

## ApiService Definitions

- An example key definition for a service is shown below:

```json
{
  "Service": "CheckWXApi",
  "RateLimit": 2,
  "Key": "put-your-api-key-here"
}
```

The rate limit is the maximum number of calls per minute.
