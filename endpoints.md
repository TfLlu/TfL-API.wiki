# BikePoint

* `/BikePoint` - Gets all bike point locations
* `/BikePoint/{id}` - Gets the bike point with the given id.
* `/BikePoint?swLat={swLat}&swLon={swLon}&neLat={neLat}&neLon={neLon}` - Gets the bike points that lie within the bounding box defined by the lat/lon of its north-west and south-east corners.
* `/BikePoint?lat={lat}&lon={lon}&radius={radius}` - Gets the bike points that lie within the locus defined by the lat/lon of its centre and a radius in metres.
* `/BikePoint/Search?query={query}` - Search for bike stations by their name, a bike points name contains location information

# AirQuality
* `/AirQuality` - Gets air quality data feed

# Journey

* `/Journey/JourneyResults/{from}/to/{to}` - Perform a Journey Planner search from the parameters specified in simple types

# Line
* `/Line/{ids}`- Gets line specified by the line id.
* `/Line/{ids}/Arrivals` - Get the list of arrival predictions for given line ids
* `/Line/{ids}/Disruption` - Get disruptions for the given line ids
* `/Line/{ids}/Disruption?startDate={startDate}&endDate={endDate}` - Get disruptions for the given line ids during provided date range
* `/Line/Mode/{modes}` - Gets line specified by provided modes.
* `/Line/Mode/{modes}/Disruption` - Get disruptions for all lines of the given modes.
* `/Line/Mode/{modes}/Disruption?startDate={startDate}&endDate={endDate}` - Get disruptions for all lines of the given modes during provided date range.
* `/Line/Mode/{modes}/Route` - Gets all lines and their valid routes for given modes, including the name and id of the originating and terminating stops for each route
* `/Line/Mode/{modes}/Status` - Gets the line status of for all lines for the given modes
* `/Line/Mode/{modes}/Status?startDate={startDate}&endDate={endDate}` - Gets the line status of for all lines for the given modes during the provided dates e.g Minor Delays
* `/Line/Route` - Get all valid routes for all lines, including the name and id of the originating and terminating stops for each route.
* `/Line/{ids}/Route` - Get all valid routes for given line ids, including the name and id of the originating and terminating stops for each route.
* `/Line/Status/{severity}` - Gets the line status for all lines with a given severity A list of valid severity codes can be obtained from a call to Line/Meta/Severity
* `/Line/{ids}/Status` - Gets the line status of for given line ids e.g Minor Delays
* `/Line/{ids}/Status/{startDate}/to/{endDate}` - Gets the line status for given line ids during the provided dates e.g Minor Delays
* `/Line/{id}/StopPoints` - Gets a list of the stations that serve the given line id
* `/Line/{id}/Timetable/{fromStopPointId}` - Gets the timetable for a specified station on the give line
* `/Line/{id}/Timetable/{fromStopPointId}/to/{toStopPointId}` - Gets the timetable for a specified station on the give line with specified destination

# Occupancy
* `/Occupancy/CarPark` - Gets the occupancy for all car parks that have occupancy data
* `/Occupancy/CarPark/{id}`- Gets the occupancy for a car park with a given id

# StopPoint
* `/StopPoint/{ids}` - Gets a list of StopPoints corresponding to the given list of stop ids.
* `/StopPoint?lat={lat}&lon={lon}&stopTypes={stopTypes}` - Gets a list of StopPoints within by the specified criteria
* `/StopPoint?swLat={swLat}&swLon={swLon}&neLat={neLat}&neLon={neLon}&stopTypes={stopTypes}` - Gets a list of StopPoints contained within a lat/long bounding box and filtered by the specified criteria.
* `/StopPoint/{id}/Arrivals` - Gets the list of arrival predictions for the given stop point id
* `/StopPoint/{id}/CanReachOnLine/{lineId}` - Gets Stopoints that are reachable from a station/line combination.
* `/StopPoint/{ids}/Disruption` - Gets all disruptions for the specified StopPointId, plus disruptions for any child Naptan records it may have.
* `/StopPoint/{ids}/Disruption?startDate={startDate}&endDate={endDate}` - Gets all disruptions for the specified StopPointId, plus disruptions for any child Naptan records it may have.
* `/StopPoint/Meta/{metadataType}` - Gets metadata for methods that act upon the Stops controller. If metadataType is "categories", gets a list of all of the available stops property categories and keys, grouped by category name. If metadataType is "stoptypes", gets a list of the available types of stops. If metadataType is "modes", gets a list of the valid modes to filter stops by.
* `/StopPoint/Mode/{modes}` - Gets a list of StopPoints filtered by the modes available at that StopPoint.
* `/StopPoint/Mode/{modes}/Disruption` - Gets a distinct list of disrupted stop points for the given modes
* `/StopPoint/Mode/{modes}/Disruption?startDate={startDate}&endDate={endDate}` - Gets a distinct list of disrupted stop points for given modes
* `/StopPoint/{id}/Route` - Returns the route sections for all the lines that service the given stop point ids
* `/StopPoint/Search/{query}` - Search StopPoints by their common name, or their 5-digit Countdown Bus Stop Code.
* `/StopPoint/ServiceTypes?id={id}` - Gets the service types for a given stoppoint
* ``

# Vehicle
* `/Vehicle/{ids}/Arrivals` - Gets the predictions for a given list of vehicle Id's.