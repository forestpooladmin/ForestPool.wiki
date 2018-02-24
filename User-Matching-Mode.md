This is one of the most important service of the platform.

## User Matching mode

In this mode, no decision will be made by system. Passengers send requests to a preferred driver and driver make the decision.

Only driver need passengers check available `trip`s that start and end close to the point he provided. Based on rating of driver or other info, passenger can send request for carpool. Driver will be able to see requests that sent to him and can either accept or reject the request. If driver didn't respond within 4 hours or 2 hours before the `trip` start, the request will be automatically rejected. User then can send another request to other drivers. 

## Implementation Details

#### trip model

Trip model represent a trip and initiated by driver. This model includes all details regarding to the trip.

`ID`: uuid

`Status`: status of the trip. Valid values are: 

    planning: driver published a planned trip and still have seats available
    confirmed: all seats are assigned and waiting for trip to begin
    gathering: 30 minutes before the trip start 
    in progress: trip is in progress
    done: trip is finished
    cancelled: if case the trip can not be fulfilled, for example driver cancelled, or all passengers cancelled

`From`: GeoHash, required field. driver provided by either type in address or drop a pin on google map, then calculate GeoHash.

`To`: GeoHash, required field. driver provided by either type in address or drop a pin on google map, then calculate GeoHash.

`PossibleStop`: GeoHash, optional. Different from `From` and `To` location, this is a place where supposed to be a location on driver's route and driver is willing to make a stop to either pickup or drop of passengers. This location will be more like a bus stop or subway stop (maybe initially predefined/set some spot and driver can only choose from those). driver provided by either type in address or drop a pin on google map, then calculate GeoHash.

`PlannedDepartureTS`: time or Int64 (Unix time) field. It represent a time window. Window size shouldn't be more than 15 minutes (no one wants to wait for too long).

`ActualDepartureTS`: time or Int64 field, default empty. Set when either driver or passenger notify the system the `trip` start. Used for future data analysis purpose.  

`DriverID`: ID of driver (the creator) of this trip.

`ConfirmedRequests`: List of **Confirmed** Passenger's request. 

`ChannelID`: Channel ID for group chat.

`CreatedAt`: timestamp the trip was created.

`UpdatedAt`: timestamp for the last update

#### Request model
This model represent a request sent by passenger.

`ID`: uuid

`PassengerID`: ID of passenger

`TripID`: ID of the trip requested to join.

`RequestStatus`: status of request

    Pending: Sent but not respond yet
    Accepted: Accepted by driver
    WithDrew: Passenger withdraw the request
    Failed: Driver rejected but avoid using word reject

`From`: GeoHash. Request location to be pickup.

`To`: GeoHash. Request location to be dropoff.

`DepartureTS`: time or Int64 (Unix time) field. 

`CreatedAt`: timestamp the request was created.

`UpdatedAt`: timestamp for the last update

Before create the model object and send the request to driver, validate if both `From` and `To` locations are among the 3 locations set in trip (doesn't have to exactly match but should be within reasonable distance)
