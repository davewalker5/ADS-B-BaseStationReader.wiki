## Overview 
The reports folder includes a Jupyter Notebook for plotting an interactive chart of the flight path for an aircraft given its address, drawing on data from the aircraft tracking database.

## Data Capture

To use the plotting notebook, capture of aircraft flight path data must be enabled using the following tracking application settings:

| Setting         | Value |
| --------------- | ----- |
| EnableSqlWriter | true  |
| TrackPosition   | true  |

With these set, capture some tracking data using the tracking application and, once the tracking session is complete, use the SQL query "summarise-flight-paths.sql" to provide a list of aircraft with tracking information, selecting one of interest from the list.

## Mapbox

If a Mapbox API key is available, the plotter can pull a ground map from Mapbox and paste it onto the floor of the resulting chart:

[Mapbox](https://www.mapbox.com)

A free subscription is sufficient. Instructions for specifying the API key are given in the notes at the top of the Jupyter Notebook.

## Running the Notebook

- Open a terminal window and change to the reports folder
- Build and activate a Python virtual environment using the following commands (macOS, Linux):

```bash
python -m venv venv
. venv/bin/activate
pip install -r requirements.txt
```

- Open the "plot-flight-path.ipynb" notebook and follow the instructions at the top of the notebook to configure it for the aircraft of interest
- Once configured, run the notebook
- An interactive chart is produced as the output
- This is also exported as an interactive HTML page to the following path:

```
ADSB-B-BaseStationReader/data/reports/flight_path_<aircraft-address>.html
```

- "aircraft_address" is the 24-bit ICAO address of the selected aircraft
- An example is shown below:

![Example Flight Path Chart](https://github.com/davewalker5/ADS-B-BaseStationReader/blob/main/Diagrams/example-flight-path.png)