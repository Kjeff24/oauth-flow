# OAUTH FLOWS
OAuth 2.0 is an authorization framework that allows third-party applications to obtain limited access to a user's resources on another service without exposing their credentials (like passwords).

## WORKFLOW
![Authorization Server Diagram](AuthorizationServer.png)

## [Authorization Server](https://docs.spring.io/spring-authorization-server/reference/overview.html)
A Spring OAuth Server (Authorization Server) is responsible for handling OAuth 2.0 authentication and authorization processes in a Spring-based application.  
It provides endpoints to issue access tokens and manage OAuth 2.0 flows like authorization code flow, client credentials flow, etc.  

### OAUTH SERVER DISCOVERY ENDPOINT
- OpenID providers publish their metadata at a well-known URL which looks like this:
```
http://localhost:8080/.well-known/openid-configuration
```
- The OpenID server also publishes the same metadata at the well-known URL for plain OAuth 2.0 authorisation servers:
```
http://localhost:8080/.well-known/oauth-authorization-server
```

## [Resource Server](https://docs.spring.io/spring-security/reference/reactive/oauth2/resource-server/index.html)
A Spring Resource Server is a service that hosts protected resources, such as APIs, and enforces OAuth 2.0 authorization by validating the access tokens issued by an OAuth Server (Authorization Server).  
The Resource Server typically receives requests from clients and validates the access token that accompanies each request to determine whether access should be granted.

## [OAuth Client](https://docs.spring.io/spring-security/reference/reactive/oauth2/client/index.html)
A Spring OAuth Client is an application or service that interacts with an OAuth Authorization Server to request access to protected resources on behalf of a user.  
The client handles the OAuth 2.0 flow to obtain access tokens from the Authorization Server and then uses these tokens to access resources on the Resource Server.


## USAGE
- Environment variable needed:
```
GITHUB-ID=your-github-id
GITHUB-SECRET=your-githud-secret
GOOGLE-ID=your-google-id
GOOGLE-SECRET=your-google-secret

AUTH_SERVER_HOST=http://docker.host.internal:8080
```
- Run:
```
-docker compose up --build -d
```
- Oauth-server username - `user` and password - `password`
- You are required to use `http://127.0.0.1:8082` to access oauth client endpoints, `http://localhost:8082` wouldn't work as a result of cookies
- Example: `http://127.0.0.1:8082/message`
  - With the example above, the user is redirected to the oauth server, after authentication, user is authorized to get resource from the resource server.

## RESOURCES
- [Authorization Server](https://docs.spring.io/spring-authorization-server/reference/overview.html)
- [OAuth2 Login](https://docs.spring.io/spring-security/reference/reactive/oauth2/login/index.html)
- [OAuth2 Client](https://docs.spring.io/spring-security/reference/reactive/oauth2/client/index.html)
- [Resource Server](https://docs.spring.io/spring-security/reference/reactive/oauth2/resource-server/index.html)
- [OAuth 2.0 Playground](https://www.oauth.com/playground/)
- [Learn OAuth 2.0](https://www.oauth.com/)
- [OAuth 2.0 General Documentation](https://oauth.net/2/)
- [OAuth 2.0 Authorization Framework](https://datatracker.ietf.org/doc/html/rfc6749)
