![Aircraft and Flight Lookup](https://github.com/davewalker5/ADS-B-BaseStationReader/blob/main/Diagrams/0500-aircraft-lookup.png)

The **Lookup** area groups four related contextual aviation tools:

- **Aircraft and Flights**
- **Schedule**
- **Route**
- **Weather**

Existing direct addresses for Schedule, Route, and Weather remain supported, while links within the UI use the tabbed Lookup addresses.

### Aircraft and Flights

The **Aircraft and Flights** tab provides transient aircraft and flight identification. It can be opened directly or from Tracking or Radar with the observed aircraft identifiers already populated.

Aircraft results may include:

- ICAO aircraft address
- Registration
- Manufacturer and model
- Model IATA and ICAO codes
- Aircraft age or manufacturing information where available

Flight results may include:

- Callsign
- IATA and ICAO flight numbers
- Airline IATA and ICAO codes
- Airline name
- Embarkation and destination
- Aircraft identifier and model information where available

Locally stored reference data is resolved first. A transient external API lookup can be used where local information is unavailable and a matching service is configured.

API-returned business data is not persisted to the local database. Successful responses are cached in Tracker Hub process memory for one hour to reduce repeated requests. Cache entries are bounded, expire automatically, and are discarded when Tracker Hub exits.

This maintains a distinction between:

- Direct ADS-B observation
- Locally curated reference data
- Transient external enrichment

### Schedule

![Airport Schedule](https://github.com/davewalker5/ADS-B-BaseStationReader/blob/main/Diagrams/0600-airport-schedule.png)

The **Schedule** tab retrieves transient airport schedule information from a configured service. Its main purpose is to support local aircraft and flight identification.

A lookup specifies:

- Airport
- API service
- Start date and time
- End date and time

The provider may restrict the maximum query interval.

Results may include the operational callsign, flight number, airline, airport identifiers, embarkation, destination, arrival or departure direction, and mapping completeness.

Where a row contains usable airport codes:

- Select an embarkation or destination **IATA code** to open Weather. The airport is resolved through local reference data, METAR is selected, and the lookup runs automatically.
- Select **Route** to open the Route tab with both endpoints populated and plotted.

Route is unavailable when either endpoint is not a valid three-letter IATA code or when the endpoints are the same.

Schedule data is transient and is not persisted. Successful responses are cached in Tracker Hub process memory for 15 minutes.

### Route

![Route Map](https://github.com/davewalker5/ADS-B-BaseStationReader/blob/main/Diagrams/0700-route-map.png)

The **Route** tab plots the direct great-circle route between two airports on a Mercator world map.

Enter the three-letter IATA codes for the origin and destination and select **Plot**. Both airports must exist in local reference data and have usable coordinates.

The result includes:

- Origin and destination codes, names, and coordinates
- Great-circle distance in nautical miles
- A sampled great-circle route line
- Endpoint markers and labels
- A world map fitted to the complete route

The route follows the shortest path over the Earth's surface. Its curved appearance results from displaying a great-circle route on a Mercator projection; it does not represent an airline's filed or operational flight path.

Route can be used directly or opened from a Schedule result with the endpoints populated and plotted automatically.

### Weather

The **Weather** tab retrieves and decodes aviation weather reports for airports held in local reference data. Available report types depend on the configured services and may include current observations (METAR) and terminal forecasts (TAF).

Weather provides observational context but remains separate from aircraft tracking.

#### METAR

![METAR Weather](https://github.com/davewalker5/ADS-B-BaseStationReader/blob/main/Diagrams/0800-METAR.png)

The page displays the raw METAR together with a decoded interpretation. Decoded information may include the airport, observation time, wind, visibility, cloud, temperature, dew point, pressure, and observation characteristics.

The original report remains visible so that the interpretation does not replace its source.

#### TAF

![TAF Weather Forecast](https://github.com/davewalker5/ADS-B-BaseStationReader/blob/main/Diagrams/0900-TAF.png)

Where a configured service supports TAF, the page displays the raw forecast together with decoded issue time, validity period, forecast conditions, wind, cloud, and temporary or becoming conditions.

Only services with the appropriate endpoint are available for the selected report type.

When Weather is opened from a Schedule row, the linked IATA code is resolved through local reference data. The tab selects METAR, chooses an available service, and retrieves the current report. An explanatory error is displayed if the airport cannot be resolved, has no valid ICAO code, or no METAR service is configured.

Weather data is transient and is not persisted. Successful responses are cached in Tracker Hub process memory for five minutes.
