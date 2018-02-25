[OAuth 2](https://tools.ietf.org/html/rfc6749#section-1.3.1) will be used for registration.

[OAuth 2](https://tools.ietf.org/html/rfc6749#section-1.3.1) and [JWT](https://tools.ietf.org/html/rfc7519) will be used for Authentication.

### Registration
Registration should be easy.

User can register using:
1. [Google OAuth 2](https://developers.google.com/identity/protocols/OAuth2) or [Google one-tap](https://developers.google.com/identity/one-tap/web/)
2. [Facebook Login](https://developers.facebook.com/docs/facebook-login)
3. [Twitter OAuth](https://developer.twitter.com/en/docs/basics/authentication/overview)
4. Registration form (might not implemented).

#### Work Flow:

If user choose one of the first 3 registration method above:
1. server needs to acquire the `Access Token` (do not auth using 'implicit grant`).  
2. Use `Access Token` to retrieve use info stored on `Resource Server`. 
3. Verify if this is a new user by checking our `User Profile` model (Resource source should be recorded as well, `google`, `Facebook` or `Twitter`). If not exist, create user profile. 

new user: Since users are registered via OAuth, after acquire `Access Token`, we can retrieve user info stored on resource server. A user might have registered in all resource servers(have account in google, facebook and twitter). That is said, a user is able to have 3 accounts in our system (1 via google, 1 via facebook and 1 via twitter). 

### Authorization

Authentication will use OAuth.  After successfully acquire `Access Token`, check our `User Profile` model and generate a `JWT` token for the user.

Authorized users will carry `JTW` token. But not recommended to put sensitive info in `claim` if using http.

API Gateway will responsible for verifying the `JWT` token for each request. If user didn't have `JWT` token, redirect to `login`. If decode `JWT` failed, redirect as well. Then use gRPC to talk to other services. 

Issues:

Since this is a mobile app, We shouldn't log user out after close the app. But also, we need to periodically re-verify user somehow. Also, enable touch ID for quick login.