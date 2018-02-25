Welcome to the ForestPool wiki!

## Intro:

ForestPool is a **regional** car pool platform. It is free to use for both passengers and drivers.

## Components:

As for current design, the system will developed using microservices architecture.

Service components includes:
1. [Registration and Authentication](https://github.com/forestpooladmin/ForestPool/wiki/Registration-and-Authentication): User registration and  authentication.
2. [ID Verification](https://github.com/forestpooladmin/ForestPool/wiki/ID-Verification): Verify user ID to protect each other.
3. Matching system: Core system. Responsible for matching passengers and drivers. Planned 2 types of matching, [User Matching mode](https://github.com/forestpooladmin/ForestPool/wiki/User-Matching-Mode) and [System Matching mode](https://github.com/forestpooladmin/ForestPool/wiki/System-Matching-Mode).
4. Rating system: Rating can be given by system and other persons.
5. Group Chatting system: Temporary group chat.
6. Gifting system: Handling payments and gifts.
7. Notification system: send reminder via SMS or email.
8. API Gateway: Client (mobile apps) will not talk to each services directly, but via API Gateway. API Gateway will verify the authentication token and distribute to other services via gRPC.

## How It Works:

ForestPool is car pool platform targeting daily work commuters. It will provide 2 carpool windows, morning rush hour and night rush hour.

If you drive to work everyday, you can post your schedule and route, called `trip`, on the platform along with at most 1 stop you can make. Passengers can search available `trip`s and if there is a `trip` matched, he can send a request to driver. Driver can either `accept` or `reject` the request. A driver can accept at most 3 requests for a `trip`. 

In order to avoid flushing the request of the same trip to more than 1 driver, as a passenger, in each carpool window, you can have at most 1 un-responded request. However, passenger can withdraw the un-responsed request and send a new request. Each passenger can have only 1 matched `trip` in each window.

In order protect each others' privacy, when match succeeded, instead of giving each others contact info (phone number or email), we create a temporary group chat so that they can communicate with each other. Once trip is done, the group chat will be deleted (Later on, we can develop or integrate a tiny social app).

Driver will not get paid for the trip. As a driver, he will not get paid by platform or passenger. But driver can create a wishlist from amazon or other online merchant. Passengers can optionally contribute/donate for his wishlist. Gifting system will maintain a pool for each user, once the amount in his pool can cover the price of item in his wishlist, we will send gift to driver directly by purchasing the item from online merchant and send to driver directly.

