Welcome to the TfL-API wiki!

#API Endpoints

* Current API Version: **dev**
* Current API Host: **dev.tfl.lu**

Current BaseURI: **https://dev.tfl.lu/dev**

## BikePoint

Endpoint | Description / Example
--- | ---
`/BikePoint` | Gets all bike point locations <br /><br />https://dev.tfl.lu/dev/BikePoint
`/BikePoint/{id}` | Gets the bike point with the given id. <br /><br />https://dev.tfl.lu/dev/BikePoint/velok:29
`/BikePoint/box/{swLon}/{swLat}/{neLon}/{neLat}` | Gets a list of bike points contained within a long/lat bounding box. <br /><br />https://dev.tfl.lu/dev/BikePoint/box/6.10/49.5/6.11/49.55
`/BikePoint/around/{lon}/{lat}/{radius}` | Gets the bike points that lie within the locus defined by the lon/lat of its centre and a radius in metres. <br /><br />https://dev.tfl.lu/dev/BikePoint/around/6.113204/49.61028/100000
`/BikePoint/Search`<br />`?query={query}` | Search for bike stations by their name, a bike points name contains location information <br /><br />https://dev.tfl.lu/dev/BikePoint/Search/Esch

## Weather

Endpoint | Description / Example
--- | ---
`/Weather` | Gets the current weather situation (same format as openweathermap)<br /><br />https://dev.tfl.lu/dev/Weather

## Journey

Endpoint | Description / Example
--- | ---
`/Journey/{from}/to/{to}` | Perform a Journey Planner search from the parameters specified in simple types <br /><br />https://dev.tfl.lu/dev/Journey/49.59744,6.14077/to/49.542,6.19942

## Occupancy
Endpoint | Description
--- | ---
`/Occupancy/CarPark` | Gets the occupancy for all car parks that have occupancy data. <br /><br />https://dev.tfl.lu/dev/Occupancy/CarPark
`/Occupancy/CarPark/{id}`| Gets the occupancy for a car park with a given id. <br /><br />https://dev.tfl.lu/dev/Occupancy/CarPark/vdl:22

## StopPoint

Endpoint | Description
--- | ---
`/StopPoint` | Gets a list of all StopPoints. <br /><br />https://dev.tfl.lu/dev/StopPoint
`/StopPoint/{id}` | Gets the StopPoint of the given id. <br /><br />https://dev.tfl.lu/dev/StopPoint/200901011
`/StopPoint/Departures/{id}` | Gets departures of StopPoint of the given id. <br /><br />https://dev.tfl.lu/dev/StopPoint/Departures/200901011
`/StopPoint/around/{lon}/{lat}/{radius}` | Gets the stop points that lie within the locus defined by the lon/lat of its centre and a radius in metres. <br /><br />https://dev.tfl.lu/dev/StopPoint/around/6.050872/49.616989/800
`/StopPoint/box/{swLon}/{swLat}/{neLon}/{neLat}` | Gets a list of stop points contained within a long/lat bounding box. <br /><br />https://dev.tfl.lu/dev/StopPoint/box/6.10/49.5/6.11/49.55
`/StopPoint/Search/{query}` | Search StopPoints by their common name, zip, city, street name, address,... <br /><br />https://dev.tfl.lu/dev/StopPoint/search/Schoenach
