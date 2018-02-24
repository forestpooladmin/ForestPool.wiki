In this mode, matching will be made by system.

Both driver and passenger can setup trip based preference or account level preference. System will match each other if both meet preferences.

Driver still needs to post their planned trip, but can enable `auto matching` option. `auto matching` doesn't mean any driver will accept any request. In user profile, User should be able to set preference/filter for `auto matching`, for example: only accept user passed ID verification or higher rating.

In terms for Passenger, instead of searching for drivers, send a `auto matching` request and system looks for matched trip.

System matching mode and User Matching mode should be able to mixed.


| Driver | Passenger |  description|
-------- | ----------|--------------|
| auto-matching | user-matching | passengers select a trip and send a request to driver. Driver though in `auto matching` mode, it doesn't mean driver will accept any request. System will reject the request (not immediately) for driver if passenger doesn't match driver's preference for `auto matching`. |
| user-matching | auto-matching | Passenger submit a auto matching request to system instead to a driver. System send a request for passenger to drivers that meet passenger's preference. Driver manually accept or `reject` the request |
| auto-matching | auto-matching | Both passengers and driver use auto matching. System matches each other if they both meet each other's auto-matching preference. Otherwise keep matching |


This means that a driver might post a trip not in `auto matching` mode, and a passenger request a ride with `auto matching` on.