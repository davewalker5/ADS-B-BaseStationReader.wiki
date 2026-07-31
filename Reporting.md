ADS-B BaseStation Reader includes an external reporting suite implemented using Jupyter notebooks.

The integrated application focuses on operational awareness during an observation session:

- what is currently being observed;
- which aircraft are active;
- current tracking statistics; and
- session progress.

The reporting notebooks serve a different purpose.

They analyse historical observation data accumulated across multiple sessions, helping identify longer-term patterns that are difficult or impossible to interpret while tracking is in progress.

The reports operate directly against the application's SQLite database but remain read-only. They do not modify observation data or reference data.

## Reporting Philosophy

The reports are intended to answer questions such as:

- How active has aircraft observation been over time?
- Which aircraft are regularly observed?
- When is local airspace busiest?
- Which sessions were particularly productive?

The reports deliberately focus on describing observations rather than predicting future activity.

The reporting suite therefore complements the live application rather than duplicating it.

## Observation Sessions

Observation sessions are the primary unit of reporting.

Each session represents one deliberate period of aircraft observation using a particular tracking profile.

Reports aggregate information across many completed sessions to build a broader picture of observation activity.

This means that reports generally describe trends rather than individual aircraft movements.

## Session Overview Report

The Session Overview report summarises historical observation sessions.

Rather than examining individual aircraft, it treats each session as a single observation event.

Typical information includes:

- number of sessions
- observation duration
- aircraft tracked
- position records
- session activity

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

- registration
- aircraft model
- manufacturer
- operator

Typical questions answered include:

- Which aircraft are observed most frequently?
- Which aircraft regularly appear within receiver range?
- Which aircraft have only been observed once?
- Which aircraft remain unidentified?

Because observations are accumulated across multiple sessions, a frequently observed aircraft is not necessarily one that remained visible for long periods during a single session.

Instead it often indicates an aircraft that regularly operates within reception range.

## Temporal Activity Report

The Temporal Activity report examines when observations occur.

Observation data is grouped into time periods to reveal longer-term patterns.

Examples include:

- hour of day
- day of week
- month
- observation frequency

This helps answer questions such as:

- When is local airspace busiest?
- Are weekends quieter than weekdays?
- Are there seasonal changes in observation activity?

The report describes when observations were made.

It does not attempt to infer why those patterns exist.

Activity levels may reflect both aircraft movements and the times at which observation sessions were undertaken.

## Understanding Aggregated Reports

The reporting notebooks aggregate many individual ADS-B messages into progressively higher-level summaries.

A typical progression is:

```
ADS-B messages
        ↓
Tracked aircraft
        ↓
Observation session
        ↓
Historical report
```

Each level intentionally removes detail while making larger patterns easier to recognise.

For example, thousands of individual position messages may ultimately contribute to a single aircraft count within a completed observation session.

Similarly, many observation sessions may be combined into a single monthly activity chart.

## Interpreting Report Results

Reports should be interpreted as summaries of observation activity rather than complete descriptions of local air traffic.

Several factors influence reported results, including:

- observation session duration;
- receiver location;
- antenna performance;
- tracking profile configuration;
- aircraft movements;
- completeness of local reference data.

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
- How has observation activity changed over time?
- What longer-term patterns can be identified?

Together they provide both operational awareness during observation and historical analysis afterwards.