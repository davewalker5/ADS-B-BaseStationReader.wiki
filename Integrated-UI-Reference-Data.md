![Import Reference Data](https://github.com/davewalker5/ADS-B-BaseStationReader/blob/main/Diagrams/1400-reference-data-import.png)

The **Reference Data** area contains **Import**, **Provenance**, **Aircraft**, **Airlines**, **Airports**, **Flights**, **Manufacturers**, and **Models** tabs.

Reference data supports human-readable identification of observations, including:

- Mapping ICAO aircraft addresses to registrations, manufacturers, and models
- Mapping operational callsigns to recognisable flights
- Associating flights with airlines, origins, and destinations
- Resolving aircraft models and manufacturers

ADS-B BaseStation Reader uses local reference data exclusively, with no external API fallback, when resolving historical records. Reference data is therefore distinct from both directly observed ADS-B data and transient external lookup results.

### Import

The **Import** tab loads locally managed CSV reference data into the tracker database.

Supported datasets include:

- Aircraft
- Airlines
- Airports
- Flight mappings
- Manufacturers
- Aircraft models

Only data that may legitimately be stored and reused should be imported. Before importing, check the applicable licence, terms, copyright, attribution requirements, and any restrictions on storage, caching, transformation, or reuse.

Public availability does not necessarily imply permission for permanent storage. Every imported row must therefore be associated with an explicit provenance record.

### Provenance

![Reference Data Provenance](https://github.com/davewalker5/ADS-B-BaseStationReader/blob/main/Diagrams/1500-reference-data-provenance.png)

The **Provenance** tab records where imported data came from and the licence under which it is used.

| Field                | Purpose                                                                 |
| -------------------- | ----------------------------------------------------------------------- |
| **Source Reference** | Short local identifier used by import files                             |
| **Source**           | Organisation, publication, repository, or other source                  |
| **Source URL**       | URL identifying the source where appropriate                            |
| **Dataset**          | Specific dataset, file, feed, query, or publication                     |
| **Version**          | Revision, snapshot date, extraction date, commit, or similar identifier |
| **Licence**          | Licence or legal basis permitting storage and reuse                     |

A provenance record might describe an FAA publication and revision, a Wikidata extraction and date, a GitHub-hosted dataset and commit, or a locally curated dataset.

#### Import Workflow

1. Open **Reference Data > Provenance**.
2. Create a record describing the source dataset.
3. Give it a unique **Source Reference**.
4. Add that Source Reference to each applicable CSV row.
5. Open **Reference Data > Import** and import the dataset.

A provenance record may be shared by rows originating from the same dataset and version. Different datasets, versions, extracts, or licences should use separate records where necessary to preserve an accurate audit trail.

Recording provenance makes it possible to determine where a value came from, which dataset and version supplied it, which licence applies, and which records belong to a particular source.

> [!IMPORTANT]
> Do not import data from an API, website, publication, repository, or other source unless its licence and terms permit the intended storage and reuse.
>
> Where a source permits transient lookup but not permanent retention, use **Lookup > Aircraft and Flights** instead.

For persistent enrichment, prefer sources that explicitly permit indefinite local retention and reuse. Sources with subscription-dependent or limited retention may be suitable for transient lookup, but should generally not populate the persistent reference-data model.

### Aircraft

![Reference Data Aircraft](https://github.com/davewalker5/ADS-B-BaseStationReader/blob/main/Diagrams/1600-reference-aircraft.png)

The **Aircraft** tab searches and maintains the aircraft reference records used to turn received ICAO addresses into recognisable registrations, manufacturers, and models.

Aircraft can be found by:

- **ICAO address**
- **Registration**
- A combination of both values

At least one filter is required. This prevents an unfiltered search from loading the complete aircraft reference table, which may contain hundreds of thousands of records. Search results are shown beneath the filters and include the ICAO address, registration, model, manufacture year, age, provenance reference, and a Delete action.

Select a result row to load it into the aircraft editor. The editor contains:

| Field            | Purpose                                                                                      |
| ---------------- | -------------------------------------------------------------------------------------------- |
| **ICAO address** | The aircraft's unique 24-bit ICAO address                                                    |
| **Registration** | The aircraft registration or tail number                                                     |
| **Manufactured** | The year in which the aircraft was manufactured, where known                                 |
| **Age**          | The recorded aircraft age, where known                                                       |
| **Manufacturer** | Selects the manufacturer and limits the available model choices                              |
| **Model**        | Selects a model belonging to the chosen manufacturer                                         |
| **Provenance**   | Records the source of the aircraft data as `<Source Reference> - <Source>`                    |

Changing the manufacturer clears a model selection that does not belong to the newly selected manufacturer. This prevents an aircraft from being saved with an inconsistent manufacturer and model combination.

The editor remains available when no search result is selected, allowing a new aircraft to be entered manually:

1. Open **Reference Data > Aircraft**.
2. Enter the aircraft properties.
3. Select the manufacturer and then the corresponding model.
4. Select the provenance record describing the source of the information.
5. Select **Save aircraft**.

To update an aircraft, find it using the filters, select its result row, change the required fields, and select **Save aircraft**. The **Clear** action resets the editor and returns it to add mode without changing the database.

To delete an aircraft, select the trash icon in the result row's **Delete** column. Review the confirmation dialog and select **Delete aircraft** to continue, or cancel to leave the record unchanged.

Aircraft can still be searched and reviewed while a live tracking session is active. Editing, saving, and deletion are unavailable until the live session ends, preventing reference records from being changed while they may be in use by tracking.

### Airlines

![Reference Data Airlines](https://github.com/davewalker5/ADS-B-BaseStationReader/blob/main/Diagrams/1700-reference-airlines.png)

The **Airlines** tab searches and maintains airline reference records used to associate flight callsigns and codes with recognisable airline names.

Airlines can be found by:

- **IATA code**
- **ICAO code**
- **Name**
- A combination of these values

At least one filter is required, preventing an unfiltered request from loading the complete airline table. Results are shown beneath the filters and include the IATA code, ICAO code, airline name, provenance reference, and a Delete action.

Select a result row to load it into the airline editor. The editor contains:

| Field          | Purpose                                                                   |
| -------------- | ------------------------------------------------------------------------- |
| **IATA code**  | The airline's two-character IATA designator, where available              |
| **ICAO code**  | The airline's three-character ICAO designator, where available            |
| **Name**       | The airline's recognisable name                                           |
| **Provenance** | Records the source of the airline data as `<Source Reference> - <Source>` |

The editor remains available when no result is selected, allowing a new airline to be entered manually:

1. Open **Reference Data > Airlines**.
2. Enter the airline's IATA code, ICAO code, and name as applicable.
3. Select the provenance record describing the source of the information.
4. Select **Save airline**.

To update an airline, find it using the filters, select its result row, change the required fields, and select **Save airline**. The **Clear** action resets the editor and returns it to add mode without changing the database.

To delete an airline, select the trash icon in the result row's **Delete** column. Review the confirmation dialog and select **Delete airline** to continue, or cancel to leave the record unchanged.

Airlines can still be searched and reviewed while a live tracking session is active. Editing, saving, and deletion are unavailable until the live session ends.

### Airports

![Reference Data Airports](https://github.com/davewalker5/ADS-B-BaseStationReader/blob/main/Diagrams/1800-reference-airports.png)

The **Airports** tab searches and maintains airport reference records used by flight routes, schedules, weather lookups, and historical identification.

Airports can be found by:

- **IATA code**
- **ICAO code**
- **Name**
- A combination of these values

At least one filter is required, preventing an unfiltered request from loading the complete airport table. Results are shown beneath the filters and include the IATA code, ICAO code, airport name, latitude, longitude, provenance reference, and a Delete action.

Select a result row to load it into the airport editor. The editor contains:

| Field          | Purpose                                                                   |
| -------------- | ------------------------------------------------------------------------- |
| **IATA code**  | The airport's three-character IATA location code                          |
| **ICAO code**  | The airport's four-character ICAO location indicator                      |
| **Name**       | The airport's recognisable name                                           |
| **Latitude**   | The airport latitude in decimal degrees                                   |
| **Longitude**  | The airport longitude in decimal degrees                                  |
| **Provenance** | Records the source of the airport data as `<Source Reference> - <Source>` |

The editor remains available when no result is selected, allowing a new airport to be entered manually:

1. Open **Reference Data > Airports**.
2. Enter the airport's IATA code, ICAO code, name, latitude, and longitude.
3. Select the provenance record describing the source of the information.
4. Select **Save airport**.

To update an airport, find it using the filters, select its result row, change the required fields, and select **Save airport**. The **Clear** action resets the editor and returns it to add mode without changing the database.

To delete an airport, select the trash icon in the result row's **Delete** column. Review the confirmation dialog and select **Delete airport** to continue, or cancel to leave the record unchanged. Deletion may be refused when another reference record still depends on the airport.

Airports can still be searched and reviewed while a live tracking session is active. Editing, saving, and deletion are unavailable until the live session ends.

### Flights

![Reference Data Flights](https://github.com/davewalker5/ADS-B-BaseStationReader/blob/main/Diagrams/1900-reference-flights.png)

The **Flights** tab searches and maintains flight reference records used to associate operational callsigns with flight codes, airlines, origins, and destinations.

Flights can be found by:

- **Callsign**
- **Flight IATA code**
- **Flight ICAO code**
- A combination of these values

At least one filter is required, preventing an unfiltered request from loading the complete flight table. Results are shown beneath the filters and include the callsign, IATA and ICAO flight codes, airline, origin, destination, provenance reference, and a Delete action.

Select a result row to load it into the flight editor. The editor contains:

| Field                   | Purpose                                                                  |
| ----------------------- | ------------------------------------------------------------------------ |
| **Callsign**            | The operational callsign used to identify and resolve the flight        |
| **Flight IATA**         | The flight's IATA-format code                                            |
| **Flight ICAO**         | The flight's ICAO-format code, where available                           |
| **Airline**             | Selects an existing airline reference record                             |
| **Origin airport**      | Selects the airport from which the flight originates                     |
| **Destination airport** | Selects the airport at which the flight terminates                       |
| **Provenance**          | Records the source of the flight data as `<Source Reference> - <Source>` |

Airline and airport options are populated from their corresponding reference-data tables. Create any required airline, origin, or destination records before adding a flight that refers to them.

The editor remains available when no result is selected, allowing a new flight to be entered manually:

1. Open **Reference Data > Flights**.
2. Enter the callsign and flight codes.
3. Select the airline, origin airport, and destination airport.
4. Select the provenance record describing the source of the information.
5. Select **Save flight**.

To update a flight, find it using the filters, select its result row, change the required fields, and select **Save flight**. The **Clear** action resets the editor and returns it to add mode without changing the database.

To delete a flight, select the trash icon in the result row's **Delete** column. Review the confirmation dialog and select **Delete flight** to continue, or cancel to leave the record unchanged. Deletion may be refused when another stored record still depends on the flight.

Flights can still be searched and reviewed while a live tracking session is active. Editing, saving, and deletion are unavailable until the live session ends.

### Manufacturers

![Reference Data Manufacturers](https://github.com/davewalker5/ADS-B-BaseStationReader/blob/main/Diagrams/2000-reference-manufacturers.png)

The **Manufacturers** tab searches and maintains the manufacturer reference records used to group aircraft models by their maker.

Manufacturers are found by **Name**. A name filter is required, preventing an unfiltered request from loading the complete manufacturer table. Results are shown beneath the filter and include the manufacturer name, provenance reference, and a Delete action.

Select a result row to load it into the manufacturer editor. The editor contains:

| Field          | Purpose                                                                         |
| -------------- | ------------------------------------------------------------------------------- |
| **Name**       | The recognisable name of the aircraft manufacturer                             |
| **Provenance** | Records the source of the manufacturer data as `<Source Reference> - <Source>` |

The editor remains available when no result is selected, allowing a new manufacturer to be entered manually:

1. Open **Reference Data > Manufacturers**.
2. Enter the manufacturer name.
3. Select the provenance record describing the source of the information.
4. Select **Save manufacturer**.

To update a manufacturer, find it by name, select its result row, change the required fields, and select **Save manufacturer**. The **Clear** action resets the editor and returns it to add mode without changing the database.

To delete a manufacturer, select the trash icon in the result row's **Delete** column. Review the confirmation dialog and select **Delete manufacturer** to continue, or cancel to leave the record unchanged. Deletion is refused while an aircraft model still depends on the manufacturer.

Manufacturers can still be searched and reviewed while a live tracking session is active. Editing, saving, and deletion are unavailable until the live session ends.

### Models

![Reference Data Models](https://github.com/davewalker5/ADS-B-BaseStationReader/blob/main/Diagrams/2100-reference-models.png)

The **Models** tab searches and maintains aircraft model reference records and associates each model with its manufacturer.

Models can be found by:

- **Manufacturer name**
- **Model name**
- **Model ICAO**
- A combination of these values

At least one filter is required, preventing an unfiltered request from loading the complete model table. Manufacturer and model names use case-insensitive substring matching, so a fragment such as `irbu` matches `Airbus`. Model ICAO matching is also case-insensitive and accepts partial codes.

Results are shown beneath the filters and include the manufacturer, model name, IATA and ICAO codes, provenance reference, and a Delete action.

Select a result row to load it into the model editor. The editor contains:

| Field            | Purpose                                                                |
| ---------------- | ---------------------------------------------------------------------- |
| **Manufacturer** | Selects an existing manufacturer reference record                      |
| **Model name**   | The recognisable aircraft model or variant name                        |
| **IATA code**    | The model's IATA aircraft-type code, where available                   |
| **ICAO code**    | The model's ICAO aircraft-type designator, where available             |
| **Provenance**   | Records the source of the model data as `<Source Reference> - <Source>` |

Manufacturer options are populated from the manufacturer reference table. Create the required manufacturer before adding a model that refers to it.

The editor remains available when no result is selected, allowing a new model to be entered manually:

1. Open **Reference Data > Models**.
2. Select the manufacturer.
3. Enter the model name and any available IATA or ICAO codes.
4. Select the provenance record describing the source of the information.
5. Select **Save model**.

To update a model, find it using the filters, select its result row, change the required fields, and select **Save model**. The **Clear** action resets the editor and returns it to add mode without changing the database.

To delete a model, select the trash icon in the result row's **Delete** column. Review the confirmation dialog and select **Delete model** to continue, or cancel to leave the record unchanged. Deletion is refused while an aircraft record still depends on the model.

Models can still be searched and reviewed while a live tracking session is active. Editing, saving, and deletion are unavailable until the live session ends.
