![Database Sessions](https://github.com/davewalker5/ADS-B-BaseStationReader/blob/main/Diagrams/1000-database-session.png)

The **Database** area provides access to persisted observation sessions, aircraft tracking records, tracking exclusions, and the equipment register. It opens on **Sessions** and also contains **Tracking Records**, **Session Editor**, **Excluded Addresses**, **Excluded Callsigns**, **Equipment Type**, and **Equipment**.

These views represent observations written to the Tracker Hub SQLite database and remain separate from the current in-memory aircraft collection. Historical sessions can be edited or deleted only while no observation session is active.

### Sessions

The **Sessions** tab presents the context recorded for each observation run.

Its filters include:

- A selector containing sessions started within the configured recent-history period, seven days by default
- An unrestricted **From start date**
- An unrestricted **To start date**

Date filters apply to the session start date and are not limited by the recent-session selector. Older sessions can therefore be found without first appearing in the dropdown.

Results show the persisted session data other than internal identifiers:

- Start date and time
- Tracking profile
- Receiver host and port
- Receiver latitude, longitude, and elevation
- Minimum and maximum altitude limits
- Maximum distance
- Included behaviours
- Session notes
- Whether equipment is associated with the session

The notebook action opens notes in a modal. The equipment action appears between Notes and Analysis. It is greyed out when the session has no associated equipment; otherwise, select it to open a dialog listing the equipment type and name for every associated item. The chart action opens the same persisted analysis used by Live Tracker Summary: session context, observation totals, identification coverage, and session highlights.

When no session is active, the **Edit** action appears immediately after the analysis action. Select it to open **Database > Session Editor** with that session loaded.

The **Delete** action appears immediately after Edit. Select it to open a confirmation dialog describing the permanent deletion. Confirming removes the session, all of its tracked-aircraft records, and their stored positions. Cancelling leaves the session unchanged.

The Edit and Delete actions are unavailable while an observation session is active.

Select **Records** to open Tracking Records filtered to that session. This also works for a session outside the recent-history dropdown; Tracking Records then shows a temporary **Selected session (outside recent list)** option.

### Session Editor

![Database Session Editor](https://github.com/davewalker5/ADS-B-BaseStationReader/blob/main/Diagrams/1150-database-session-editor.png)

The **Session Editor** tab updates the name, equipment associations, and notes stored with a completed observation session. It is laid out like **Live Tracker > Session**, showing the recorded receiver and tracking-profile context alongside the editable values.

The editor displays:

- Tracking profile
- Receiver host and port
- The recorded tracking-profile snapshot, including receiver position, tracking limits, and included behaviours
- Session start time
- Editable session name
- Editable session equipment
- Editable session notes
- The **Save session** action
- The **Delete session** action

The session name, equipment associations, and notes can be changed. The receiver host and port, tracking profile, profile snapshot, and other recorded parameters remain fixed because they describe the tracking configuration and receiver connection used during the observation.

The Equipment table shows each associated equipment type and equipment name. Select **Add** to choose an equipment type and then select an unassociated equipment item from the dialog. The association is saved immediately. Use a row's trash action to remove an association immediately. Equipment choices are drawn from the records maintained under **Equipment Type** and **Equipment**.

To edit a session:

1. Make sure that no observation session is active.
2. Open **Database > Sessions** and find the required session.
3. Select its **Edit** action.
4. Update the session name or notes and select **Save session** to persist those fields.
5. Add or remove equipment as required; equipment association changes are persisted as they are made.

To delete the loaded session, select **Delete session** and review the confirmation dialog. Confirming deletes the session, its tracked-aircraft records, and all positions stored for those records. Cancelling closes the dialog without changing the database.

The **Session Editor** tab and the per-session Edit and Delete actions are unavailable while any observation session is active. This prevents historical session names, notes, and equipment associations from being changed or removed during live tracking.

### Tracking Records

![Database Tracking Records](https://github.com/davewalker5/ADS-B-BaseStationReader/blob/main/Diagrams/1100-database-tracking.png)

The **Tracking Records** tab searches aircraft observations associated with sessions. Links from Live Tracker callsigns and ICAO addresses open this tab with the corresponding filter applied.

Filters include:

- Observation session and date range
- ICAO aircraft address and callsign
- Aircraft registration
- Airline name, IATA code, or ICAO code
- Flight number
- Tracking status
- Minimum and maximum altitude
- Maximum receiver distance
- Presence or absence of position history
- Locked or completed records only

Filters can be combined.

The Session selector identifies recent observations by profile name and local start time. Its history window is controlled by the database-browser configuration and defaults to seven days. A Records link from Sessions can also select an older session directly.

Search results summarise:

| Column         | Description                                         |
| -------------- | --------------------------------------------------- |
| Record         | Tracking-record identifier                          |
| Aircraft       | Callsign, ICAO address, and registration when known |
| First seen     | Beginning of the observation                        |
| Last seen      | End or latest point of the observation              |
| Duration       | Elapsed observation time                            |
| Altitude range | Minimum and maximum observed altitude               |
| Distance range | Minimum and maximum receiver distance               |
| Positions      | Number of recorded position points                  |
| Status         | Persisted tracking state                            |

Select **View** to open the complete historical record.

The database remains available for read-only browsing while live tracking and continuous persistence continue.

### Historical Aircraft Record

![Aircraft Record](https://github.com/davewalker5/ADS-B-BaseStationReader/blob/main/Diagrams/1200-aircraft-record.png)

The historical record combines the information captured during one tracked-aircraft observation.

It may include:

- Callsign, ICAO address, status, duration, and message count
- Position count, altitude range, and distance range
- First and last seen times
- Squawk and final telemetry
- Locally resolved aircraft, manufacturer, and model information
- Locally resolved flight, airline, embarkation, and destination information
- First and final stored positions
- Notes associated with the aircraft's ICAO address

Aircraft and flight identification are independent. A historical observation remains useful even when some enrichment data is unavailable.

First and final stored positions are the boundaries of the persisted position history; they do not imply that the aircraft was physically first or last present at those exact locations.

Where sufficient position history exists, the record links to **Flight Profile** and **Flight Path**.

#### Aircraft Notes

The **Aircraft notes** panel records information about the aircraft identified by the historical record's 24-bit ICAO address. Because notes are associated with the address rather than an individual tracking-record identifier, the same notes appear whenever that aircraft is viewed across different records and observation sessions.

Each row shows the date and local time at which the note was added and a preview of its text. Notes of up to 120 characters are shown in full; longer notes show the first 120 characters followed by an ellipsis. Select the preview to open the complete note.

![Aircraft Note](https://github.com/davewalker5/ADS-B-BaseStationReader/blob/main/Diagrams/1220-aircraft-note.png)

When no tracking session is active, select **Add** to enter a new note. The current date and time are recorded automatically when the note is saved. To remove a note, select its trash icon and confirm the deletion. Adding and deleting notes are unavailable while a tracking session is in progress; existing notes remain available to read.

#### Flight Profile

Flight Profile presents altitude behaviour through the recorded observation.

Summary information includes initial, final, minimum, and maximum altitude; closest and furthest receiver distance; duration; and recorded-position count.

Interactive charts show:

- Altitude versus receiver distance
- Altitude versus elapsed observation time

Positions remain in chronological order, so a distance-based chart may move in both directions as an aircraft approaches and then recedes.

#### Flight Path

![Three-Dimensional Flight Path](https://github.com/davewalker5/ADS-B-BaseStationReader/blob/main/Diagrams/1300-3D-flight-ribbon.png)

Flight Path provides geographic and three-dimensional representations of stored position history.

It may include:

- Two-dimensional geographic and interactive three-dimensional paths
- Start and end markers
- Receiver-relative positioning and a ground trace
- Altitude representation
- Separate segments where reception gaps occur
- Position, aircraft, and flight context
- Optional geographic ground imagery

The three-dimensional flight ribbon allows altitude change and horizontal movement to be interpreted together. The scene can be rotated, panned, zoomed, and inspected from different viewpoints. Colouring can represent values such as altitude, elapsed time, or receiver distance.

The Integrated UI incorporates commonly used analysis previously developed in the project's reporting notebooks. The notebooks remain useful for experimental analysis, custom reporting, new visualisations, and standalone exports.

##### Optional Mapbox Ground Imagery

Mapbox imagery can provide geographic context beneath flight-path visualisations:

```json
"Mapbox": {
  "AccessToken": "your-mapbox-access-token",
  "Style": "streets-v12"
}
```

If no access token is configured, or remote imagery cannot be retrieved, flight-path analysis remains usable without it.


### Excluded Addresses

![Database Excluded Addresses](https://github.com/davewalker5/ADS-B-BaseStationReader/blob/main/Diagrams/1325-database-excluded-addresses.png)

The **Excluded Addresses** tab manages ICAO aircraft addresses that should be ignored by tracking. Enter a full or partial address and select **Search addresses** to filter the list. Searches are normalised to uppercase, and **Clear filter** restores the complete list.

To add an exclusion, select **Add**. The dialog accepts a six-character hexadecimal ICAO address:

![Add Excluded Address](https://github.com/davewalker5/ADS-B-BaseStationReader/blob/main/Diagrams/1335-add-excluded-address.png)

Select **Save** to persist the exclusion or **Cancel** to close the dialog without making a change. Addresses are trimmed and normalised to uppercase before saving. Adding an address that is already present does not create a duplicate.

Each result row has a trash action. Select it and confirm the removal to allow that address to be tracked in a subsequent observation session. Cancelling the confirmation leaves the exclusion unchanged.

### Excluded Callsigns

![Database Excluded Callsigns](https://github.com/davewalker5/ADS-B-BaseStationReader/blob/main/Diagrams/1350-database-excluded-callsigns.png)

The **Excluded Callsigns** tab manages flight callsigns that should be ignored by tracking. Enter a full or partial callsign and select **Search callsigns** to filter the list. Searches are normalised to uppercase, and **Clear filter** restores the complete list.

To add an exclusion, select **Add** and enter the callsign:

![Add Excluded Callsign](https://github.com/davewalker5/ADS-B-BaseStationReader/blob/main/Diagrams/1360-add-excluded-address.png)

Select **Save** to persist the exclusion or **Cancel** to close the dialog without making a change. Callsigns are trimmed and normalised to uppercase before saving. Adding a callsign that is already present does not create a duplicate.

Each result row has a trash action. Select it and confirm the removal to allow that callsign to be tracked in a subsequent observation session. Cancelling the confirmation leaves the exclusion unchanged.

The tracker loads both exclusion lists when a tracking session starts. Additions and removals made during an active session therefore take effect when the next session starts. Removing an exclusion changes future tracking behaviour only; it does not delete existing sessions or historical aircraft records.

### Equipment Type

![Database Equipment Types](https://github.com/davewalker5/ADS-B-BaseStationReader/blob/main/Diagrams/1365-database-equipment-types.png)

The **Equipment Type** tab maintains the categories used to organise equipment, such as Antenna, Computer, or SDR Dongle.

Search by a full or partial name, or leave the filter empty to list all types. Select **Add** to open an empty editor, enter a name, and select **Save**. The pencil action loads an existing type into the editor; update its name and save the change. **Cancel** clears the editor without saving.

Equipment type names must be unique. The trash action deletes an unused type. A type cannot be deleted while equipment records refer to it; edit or delete those equipment records first.

### Equipment

![Database Equipment](https://github.com/davewalker5/ADS-B-BaseStationReader/blob/main/Diagrams/1370-database-equipment.png)

The **Equipment** tab maintains the individual items that can be associated with observation sessions.

Search by a full or partial equipment name and optionally restrict results to one equipment type. Select **Add**, enter the equipment name, choose its type, and save the record. The pencil action loads an existing item so that its name or type can be changed. **Cancel** clears the editor without saving.

Equipment names must be unique. The trash action deletes an equipment record only when it is not associated with any observation session. Historical associations must be removed through **Session Editor** before the equipment record can be deleted.
