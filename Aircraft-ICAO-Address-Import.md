# Aircraft ICAO Address Import

## Overview

The aircraft ICAO address import tool fills missing 24-bit ICAO addresses on existing Flight Recorder aircraft. It matches aircraft registrations against an ADS-B BaseStation Reader SQLite database.

The tool does not add aircraft, overwrite existing addresses, or modify the BaseStation Reader database. Imported addresses must be six hexadecimal characters and are stored in uppercase.

> [!IMPORTANT]
> Aircraft identification data in the ADS-B BaseStation Reader database forms part of its enrichment data and should be loaded only from sources whose licences and terms permit permanent local storage, transformation, and reuse.
>
> Please see the application's Wiki documentation on provenance for further details.
>
> The ICAO address importer assumes that all source data complies with the applicable licensing terms. The importer does not verify data provenance or licensing rights.

## Prerequisites

- Python 3.10 or later
- An [ADS-B BaseStation Reader](https://github.com/davewalker5/ADS-B-BaseStationReader) SQLite database populated with aircraft `Registration` and `Address` details
- A Flight Recorder database with aircraft records for which the address is to be populated

Back up the Flight Recorder database before running maintenance operations against important data.

The source is opened in SQLite's immutable read-only mode. Stop both the ADS-B BaseStation Reader and Flight Recorder applicatins before running the import. This prevents concurrent source changes and allows the tool to read databases from locations where SQLite cannot create lock or journal sidecar files.

## Running the Import

From the repository root, supply both database paths:

```bash
python3 tools/import_aircraft_icao_addresses.py \
  --source-db /path/to/aircrafttracker.db \
  --target-db /path/to/flightrecorder.db
```

Alternatively, set the default paths using environment variables:

```bash
export AIRCRAFT_TRACKER_DB=/path/to/aircrafttracker.db
export FLIGHT_RECORDER_DB=/path/to/flightrecorder.db
python3 tools/import_aircraft_icao_addresses.py
```

Command-line paths take precedence over environment-variable values.

### Previewing Changes

Use `--dry-run` to validate both databases and report the changes without writing to Flight Recorder:

```bash
python3 tools/import_aircraft_icao_addresses.py --dry-run
```

Use `--help` to display all options.

## Matching and Validation

- Registrations are matched after trimming surrounding whitespace and ignoring letter case.
- Only Flight Recorder rows with a null, empty, or whitespace-only address are eligible.
- ICAO addresses must contain exactly six hexadecimal characters without an `0x` prefix.
- Duplicate source rows with the same normalized address are accepted.
- A registration associated with different valid source addresses is ambiguous and is skipped.
- Missing, malformed, unmatched, and ambiguous source data is reported but does not prevent other valid updates.

All updates occur in one transaction. If an update fails, none of that run's changes are retained.

## Output and Exit Status

The completion summary gives the database paths, run mode, number of missing target addresses, updates, and each skipped-data category. Ambiguous registrations are listed as warnings on standard error.

A successful run returns status `0`, including a run with no eligible updates. Invalid configuration, schema problems, locked databases, or processing failures return a non-zero status with an explanatory message.

## Running the Tests

The tests use temporary databases and do not access the configured production files:

```bash
python3 -m unittest tests.test_import_aircraft_icao_addresses
```
