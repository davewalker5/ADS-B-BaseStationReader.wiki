![Import Reference Data](https://github.com/davewalker5/ADS-B-BaseStationReader/blob/main/Diagrams/1400-reference-data-import.png)

The **Reference Data** area contains **Import**, **Provenance**, and **Aircraft** tabs.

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
