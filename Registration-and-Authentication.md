### Registration
Registration should be easy.

User can register using:
1. Registration form
2. [Facebook Login](https://developers.facebook.com/docs/facebook-login)
3. [Google OAuth 2](https://developers.google.com/identity/protocols/OAuth2) or [Google one-tap](https://developers.google.com/identity/one-tap/web/)
4. [Twitter OAuth](https://developer.twitter.com/en/docs/basics/authentication/overview)

### Authorization

Authorized users will carry `JTW` token. But not recommended to put sensitive info in `claim`.

API Gateway will responsible for verifying the `JWT` token for each request. Then use gRPC to talk to other services. 