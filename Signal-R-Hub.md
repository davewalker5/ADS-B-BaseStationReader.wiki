## Overview

The Tracker Hub implements a "headless" implementation of the tracking application that exposes a Signal R hub that clients can connect to and receive tracked aircraft updates.

The hub exposes two messages:

| Name            | Data            | Comments                                                           |
| --------------- | --------------- | ------------------------------------------------------------------ |
| aircraftUpdate  | TrackedAircraft | Update to aircraft properties, including the "staleness" indicator |
| aircraftRemoved | TrackedAircraft | Aircraft has been removed and is no longer tracked                 |

The TrackedAircraft entity is declared in the BaseStationReader.Entities project.

## Configuration

The appsettings.json file and associated command-line options for the Tracker Hub are identical to that for the console-based tracking application but the following keys are ignored:

| Option              | Short Form | Setting     | Description                                                        |
| ------------------- | ---------- | ----------- | ------------------------------------------------------------------ |
| --max-rows          | -m         | MaximumRows | Maximum number of rows displayed                                   |
| ApplicationSettings | -          | Columns     | Set of column definitions for columns to be included in the output |

## Running the Hub

- Make sure an ADS-B message source is running and broadcasting on the port specified in the Tracker Hub appsettings.Development.json file
- Open a terminal window and change to the BaseStationReader.TrackerHub folder
- Make sure the following settings in the appsettings.Development.json reflect the port on which the Signal R hub is to be contactable:
  - Kestrel
  - CORS policy
- Run the following command to start the hub:

```bash
dotnet run
```

- The output should be similar to the following:

```
================================================================================
Aircraft Tracker Hub v2.6.0.0: 127.0.0.1:30003
Output will be logged to /Users/dave/Tracker/TrackerHub.log
Press ESC to stop the hub
info: Microsoft.Hosting.Lifetime[14]
      Now listening on: http://0.0.0.0:8089
info: Microsoft.Hosting.Lifetime[0]
      Application started. Press Ctrl+C to shut down.
info: Microsoft.Hosting.Lifetime[0]
      Hosting environment: Production
info: Microsoft.Hosting.Lifetime[0]
      Content root path: /Users/dave/Dropbox/MyApps/Tahoe/BaseStationReader/hub/
```

- Open a browser and browse to the local machine on the configured port number
- You should see a live tracking page giving aircraft details that update periodically
