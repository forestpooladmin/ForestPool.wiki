Welcome to the ForestPool wiki!

## Intro:

ForestPool is a **regional** car pool platform. It is free to use for both passengers and drivers.

## How Does It Work:

As for current design, the system will developed using microservices architecture.

Service components includes:
1. Registration and Authentication: User registration and  authentication.
2. ID verification: Verify user ID to protect each other.
3. Matching system: Core system. Responsible for matching passengers and drivers.
4. Rating system: Rating can be given by system and other persons.
5. Group Chatting system: In order protect each others' privacy, when match succeeded, instead of giving each others contact info (phone number or email), we create a temporary group chat so that they can communicate with each other. Later on, we can develop or integrate a tiny social app.  
6. Gifting system: Driver will not get paid for the trip. As a driver, he will not get paid by platform or passenger. But driver can create a wishlist from amazon or other online merchant. Passengers can optionally contribute/donate for his wishlist. Gifting system will maintain a pool for each user, once the amount in his pool can cover the price of item in his wishlist, we will send gift to driver directly by purchasing the item from online merchant and send to driver directly.

