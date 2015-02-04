## (401) Unauthorized

### Is your OAuth token/secret and access token/secret correct?

- Double-check your token strings.

- Consider getting a new OAuth token/secret.

### Is your bearer token revoked? (app-only authentication)

- Use latest and valid bearer token.

## (403) Forbidden

### Are you missing required parameter?

- Some endpoints have parameters which is required.

### Trying to access with app-only authentication?

- You might be trying to access to an endpoint which requires a user context.

----

[Visit here](https://dev.twitter.com/overview/api/response-codes) for more information.