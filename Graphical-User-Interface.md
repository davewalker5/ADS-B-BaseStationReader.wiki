- The repository includes a UI built using [Avalonia UI](https://www.avaloniaui.net/):

![UI](https://github.com/davewalker5/ADS-B-BaseStationReader/blob/main/Diagrams/ui-screenshot.png)

### Tracking Menu

- The tracking menu is only available when the "Live View" or "Map View" tabs are selected
- To start live tracking, select the "Start live tracking" option on this menu
- To stop live tracking, select the "Stop live tracking" option on this menu

#### Tracking Filters

- To filter the live tracking view, make sure the application is currently tracking
- Open the "Tracking Filters" dialog (Tracking > Filters)

<img src="https://github.com/davewalker5/ADS-B-BaseStationReader/blob/main/Diagrams/tracking-filters.png" alt="Tracking Filters" width="200">

- Enter the required filtering criteria and click "OK"
- To clear the live tracking filters, make sure the application is currently tracking
- Select "Clear filters"on the Tracking Menu

#### Aircraft Details Lookup

- To look-up aircraft details from the Live View or Database Search, click on the row containing the aircraft of interest
- The aircraft lookup dialog will be displayed, pre-populated with the aircraft address, and the lookup will be completed automatically:

<img src="https://github.com/davewalker5/ADS-B-BaseStationReader/blob/main/Diagrams/aircraft-lookup.png" alt="Aircraft Lookup" width="200">

- Alternatively, select the "Aircraft Lookup" option from the Tracking menu
- The same dialog is opened, but with no details pre-populated
- Enter the aircraft's ICAO address and click on the "Lookup" button to perform the lookup

#### Tracking Options

- To view/edit the tracking options, make sure the application is not currently tracking
- Open the "Tracking Options" dialog (Tracking > Options)
- The resulting dialog allows you to specify many of the tracking parameters described under "Configuration File", above

<img src="https://github.com/davewalker5/ADS-B-BaseStationReader/blob/main/Diagrams/tracking-options.png" alt="Tracking Options" width="500">

### Database Menu

- The database menu is only available when the "Database Search" tab is selected
- To search the database, select the "Search" option from the "Database" menu

<img src="https://github.com/davewalker5/ADS-B-BaseStationReader/blob/main/Diagrams/database-search.png" alt="Database Search" width="400">

- Enter the search criteria then click OK
- The database grid will be populated with any records matching the specified criteria
- To export the records currently shown in the database search results, select "Export" from the "Database" menu
- A file selection dialog will be displayed allowing you to export the results in either XLSX or CSV format
