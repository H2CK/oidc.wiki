# Nextcloud OIDC App - User Documentation

This is an OIDC Provider App for Nextcloud. This application allows to use your Nextcloud Login at other services supporting OpenID Connect.

Provided features:

- Configuration of accepted client for whom JWT Tokens are provided
- Creation of JWT Token with claims based on requested scope. (Currently supported scopes openid, profile, email, roles and groups)
- Supported signing algorithms RS256 (default) and HS256 for JWT
- Group memberships are passed as roles or groups in JWT token.
- Clients can be assigned to dedicated user groups. Only users in the configured group are allowed to retrieve an access token to fetch the JWT.
- Discovery endpoint provided
- Logout endpoint

## Endpoints

The following endpoint are available below `index.php/apps/oidc/`:

- Discovery: `GET index.php/apps/oidc/openid-configuration`
- Authorization: `GET index.php/apps/oidc/authorize`
- Token: `POST index.php/apps/oidc/token`
- UserInfo: `GET index.php/apps/oidc/userinfo`(Authentication with previously retrieved access token)
- JWKS: `GET index.php/apps/oidc/jwks`
- Logout: `GET index.php/apps/oidc/logout?refresh_token=xxx`

CORS is enable for all domains on all the above endpoints. Please ensure that a reverse proxy in front of your Nextcloud installation does not block the CORS pre-flight requests.

The discovery endpoint should be made available at the URL: `<Issuer>/.well-known/openid-configuration`. You may have to configure your web server to redirect this url to the discovery endpoint at `<Issuer>/index.php/apps/oidc/openid-configuration`.

## Limitations

Currently it is not yet possible to use an issued JWT Token to access resource at the Nextcloud instance it self. 

Client authentication to fetch token currently only supports the sending of the client credentials in the body. Basic Auth is currently not supported.

## Usage Example

### Apache Module mod_auth_openidc

Following an example configuration how to use this app with the Apache module [mod_auth_openidc](https://github.com/zmartzone/mod_auth_openidc)

```
OIDCProviderMetadataURL https://my.nextcloud-instance.com/.well-known/openid-configuration
OIDCRedirectURI https://my.other-service.com:443/oidc/callback

OIDCClientID <client_id from settings>
OIDCClientSecret <client_secret from settings>
OIDCProviderTokenEndpointAuth client_secret_post

OIDCRemoteUserClaim preferred_username
OIDCScope "openid profile email roles“
```

