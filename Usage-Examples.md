In the following some examples how to use this app are described.

## Apache Module mod_auth_openidc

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

## Other clients

In the issues section you will find a lot of closed issues on how to integrate with other OpenID Connect clients. Feel free to provide additional information on how to use the app with different clients that could be added to this Wiki page. 
