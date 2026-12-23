
[API Documentation](API-README) > Authentication

Authentication providers and token management for OpenFGA API access.

**Total Components:** 6


<p><br /></p>

## Interfaces

| Name | Description |
|------|-------------|
| [`AccessTokenInterface`](API-Authentication-AccessTokenInterface) | Represents an access token for OpenFGA API authentication. |
| [`AuthenticationInterface`](API-Authentication-AuthenticationInterface) | Interface for OpenFGA authentication strategies. |
| [`RenewableAuthenticationInterface`](API-Authentication-RenewableAuthenticationInterface) | Authentication strategy whose token can be replaced when the API refuses it. |


<p><br /></p>

## Classes

| Name | Description |
|------|-------------|
| [`AccessToken`](API-Authentication-AccessToken) | Immutable access token implementation for OpenFGA API authentication. |
| [`ClientCredentialAuthentication`](API-Authentication-ClientCredentialAuthentication) | OAuth 2.0 Client Credentials authentication strategy for OpenFGA client. |
| [`TokenAuthentication`](API-Authentication-TokenAuthentication) | Token-based authentication strategy for OpenFGA client. |

---

[← Back to API Documentation](API-README)
