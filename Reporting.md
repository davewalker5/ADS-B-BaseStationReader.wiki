ADS-B BaseStation Reader includes an external reporting suite implemented using Jupyter notebooks.

The integrated application focuses on operational awareness during an observation session:

- What is currently being observed
- Which aircraft are active
- Current tracking statistics
- Session progress

The reporting notebooks serve a different purpose.

They analyse historical observation data accumulated across multiple sessions, helping identify longer-term patterns that are difficult or impossible to interpret while tracking is in progress.

The reports operate directly against the application's SQLite database but remain read-only. They do not modify observation data or reference data.

## Reporting Philosophy

The reports are intended to answer questions such as:

- How active has aircraft observation been over time?
- Which aircraft are regularly observed?
- Which flights and callsigns are regularly observed?
- Where are aircraft most commonly observed?
- How complete is the local aviation reference database?
- When is local airspace busiest?
- Which sessions were particularly productive?

The reports deliberately focus on describing observations rather than predicting future activity.

The reporting suite therefore complements the live application rather than duplicating it.

Collectively, the reports provide historical perspectives on six aspects of aircraft observation:

- Observation sessions
- Aircraft
- Flights and callsigns
- Position history
- Reference-data coverage
- Temporal activity

## Observation Sessions

Observation sessions are the primary unit of reporting.

Each session represents one deliberate period of aircraft observation using a particular tracking profile.

Reports aggregate information across many completed sessions to build a broader picture of observation activity.

This means that reports generally describe trends rather than individual aircraft movements.

## Session Overview Report

The Session Overview report summarises historical observation sessions.

Rather than examining individual aircraft, it treats each session as a single observation event.

Typical information includes:

- Number of sessions
- Observation duration
- Aircraft tracked
- Position records
- Session activity

The report helps answer questions such as:

- How frequently has observing taken place?
- Which sessions were most productive?
- How has observing activity changed over time?

Longer sessions will often contain more observations simply because tracking remained active for longer.

For this reason the report should be interpreted alongside session duration rather than raw totals alone.

## Aircraft Activity Report

The Aircraft Activity report changes perspective from sessions to aircraft.

Instead of asking "What happened during each session?", it asks:

> Which aircraft have been observed over the lifetime of the database?

Aircraft observations are aggregated using the aircraft's ICAO 24-bit address.

Depending upon available local reference data, reports may additionally present:

- Registration
- Aircraft model
- Manufacturer
- Operator

Typical questions answered include:

- Which aircraft are observed most frequently?
- Which aircraft regularly appear within receiver range?
- Which aircraft have only been observed once?
- Which aircraft remain unidentified?

Because observations are accumulated across multiple sessions, a frequently observed aircraft is not necessarily one that remained visible for long periods during a single session.

Instead it often indicates an aircraft that regularly operates within reception range.

## Callsign & Flight Activity Report

The Callsign & Flight Activity report changes perspective from aircraft to flight operations.

Rather than asking which aircraft have been observed, it examines the flights and callsigns that have been recorded across completed observation sessions.

Where local reference data is available, observed callsigns may be associated with:

- Airline
- Flight number
- Origin airport
- Destination airport

Typical questions answered include:

- Which callsigns are observed most frequently?
- Which airlines are most commonly observed?
- Which routes regularly appear within reception range?
- Which observed callsigns remain unresolved?
- Which callsigns are suitable candidates for local reference-data enrichment?

Because flight identification depends upon locally curated reference data, reports may contain unresolved callsigns where suitable local mappings do not yet exist.

This should be interpreted as an indication of opportunities for future reference-data curation rather than incomplete observation.

## Temporal Activity Report

The Temporal Activity report examines when observations occur.

Observation data is grouped into time periods to reveal longer-term patterns.

Examples include:

- Hour of day
- Day of week
- Month
- Observation frequency

This helps answer questions such as:

- When is local airspace busiest?
- Are weekends quieter than weekdays?
- Are there seasonal changes in observation activity?

The report describes when observations were made.

It does not attempt to infer why those patterns exist.

Activity levels may reflect both aircraft movements and the times at which observation sessions were undertaken.

## Position & Flight Path Analysis Report

The Position & Flight Path Analysis report examines the geographical characteristics of historical observations.

Rather than concentrating on individual aircraft, it aggregates recorded position history to reveal larger spatial patterns.

Typical visualisations include:

- Recorded position density
- Flight-path plots
- Altitude versus distance
- Position counts by altitude band
- Richest recorded flight paths

The report helps answer questions such as:

- Where are aircraft most frequently observed?
- Which air corridors are most commonly visible?
- What altitude ranges dominate local observations?
- How does observed altitude vary with distance from the receiver?

Position-density visualisations represent accumulated observations across many completed sessions.

As the observation database grows these visualisations progressively reveal the structure of the surrounding airspace rather than the movements of individual aircraft.

Similarly, flight-path plots provide representative examples of recorded aircraft tracks rather than attempting to reproduce every historical movement.

## Reference Data Coverage Report

The Reference Data Coverage report examines the completeness of the locally curated aviation reference database.

Unlike the operational reports, its primary purpose is to assess how successfully observed aircraft and flights can be resolved using local reference data.

Typical information includes:

- Aircraft identification coverage
- Flight identification coverage
- Reference-data provenance
- Identified versus unresolved observations

The report helps answer questions such as:

- What proportion of observed aircraft are identified locally?
- What proportion of observed flights are identified locally?
- Which observations remain unresolved?
- Which provenance sources contribute to the local reference database?

The report is intended to support ongoing reference-data curation.

It does not modify the database or automatically resolve missing information, instead highlighting areas where additional locally curated reference data would improve future identification.

## Understanding Aggregated Reports

The reporting notebooks aggregate many individual ADS-B messages into progressively higher-level summaries.

A typical progression is:

```
ADS-B messages &rarr; Tracked aircraft &rarr; Observation session &rarr; Historical report
```

Each level intentionally removes detail while making larger patterns easier to recognise.

For example, thousands of individual position messages may ultimately contribute to a single aircraft count within a completed observation session.

Similarly, many observation sessions may be combined into a single monthly activity chart.

## Interpreting Report Results

Reports should be interpreted as summaries of observation activity rather than complete descriptions of local air traffic.

Several factors influence reported results, including:

- Observation session duration
- Receiver location
- Antenna performance
- Tracking profile configuration
- Aircraft movements
- Completeness of local reference data

Differences between reports therefore do not necessarily indicate changes in aircraft activity alone.

Changes in observing behaviour may also influence reported statistics.

## Relationship to Live Tracking

The integrated application and reporting notebooks serve complementary purposes.

The live application answers questions such as:

- What aircraft are currently visible?
- What is happening during this observation session?
- Which aircraft are entering or leaving reception?

The reporting notebooks answer different questions:

- What has been observed historically?
- Which aircraft appear regularly?
- Which flights and callsigns recur?
- Where are aircraft most commonly observed?
- How complete is the local reference database?
- How has observation activity changed over time?
- What longer-term patterns can be identified?

Together they provide both operational awareness during observation and historical analysis afterwards.