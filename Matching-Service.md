This is one of the most important service of the platform.

## User Request

In this mode, only driver need passengers check available `trip`s that start and end close to the point he provided. Based on rating of driver or other info, passenger can send request for carpool. Driver will be able to see requests that sent to him and can either accept or reject the request. If driver didn't respond within 4 hours or 2 hours before the `trip` start, the request will be automatically rejected. User then can send another request to other drivers. 

## Implementation Details

#### trip model

Trip model represent a trip and initiated by driver. This model includes all details regarding to the trip.

`ID`: uuid

`Status`: status of the trip. Valid values are: `planning` initiated by driver and still have seats available, `confirmed` all seats are assigned and waiting for trip to begin, `gathering`, `in progress`, 'cancelled', `done`

`From`: GeoHash, required field. driver provided by either type in address or drop a pin on google map, then calculate GeoHash.

`To`: GeoHash, required field. driver provided by either type in address or drop a pin on google map, then calculate GeoHash.

`PossibleStop`: GeoHash, optional. Different from `From` and `To` location, this is a place where supposed to be a location on driver's route and driver is willing to make a stop to either pickup or drop of passengers. This location will be more like a bus stop or subway stop (maybe initially predefined/set some spot and driver can only choose from those). driver provided by either type in address or drop a pin on google map, then calculate GeoHash.

`PlannedDepartureTS`: time or Int64 (Unix time) field. It represent a time window. Window size shouldn't be more than 15 minutes (no one wants to wait for too long).

`ActualDepartureTS`: time or Int64 field, default empty. Set when either driver or passenger notify the system the `trip` start. Used for future data analysis purpose.  

`DriverID`: Driver for this trip (also the creator of the trip).

`ConfirmedRequest`: List of **Confirmed** Passenger's request. 

`ChannelID`: Channel ID for group chat.


### 



## System Matching