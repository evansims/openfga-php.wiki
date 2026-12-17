
Service implementation for managing authentication in OpenFGA operations. This service encapsulates all authentication-related logic, providing a clean abstraction over the underlying authentication strategies. It handles token management, authentication request flows, and integrates with telemetry for monitoring authentication performance and failures. The service supports multiple authentication strategies through the AuthenticationInterface, automatically handling token refresh and error recovery patterns. It provides consistent error handling and telemetry integration across all authentication operations.

<details>
<summary><strong>Table of Contents</strong></summary>

- [Namespace](#namespace)
- [Source](#source)
- [Implements](#implements)
- [Related Classes](#related-classes)
- [Methods](#methods)

- [`getAuthorizationHeader()`](#getauthorizationheader)
  - [`sendAuthenticationRequest()`](#sendauthenticationrequest)

</details>


<p><br /></p>

## Namespace

`OpenFGA\Services`


<p><br /></p>

## Source

[View source code](https://github.com/evansims/openfga-php/blob/main/src/Services/AuthenticationService.php)


<p><br /></p>

## Implements

- [`AuthenticationServiceInterface`](API-Services-AuthenticationServiceInterface)


<p><br /></p>

## Related Classes

- [AuthenticationServiceInterface](API-Services-AuthenticationServiceInterface) (interface)


<p><br /></p>

## Methods

### getAuthorizationHeader

```php
public function getAuthorizationHeader(
    Psr\Http\Message\StreamFactoryInterface $streamFactory,
    ?callable $requestSender = NULL,
): ?string

```

Get the authorization header for API requests. Retrieves the current authorization header, automatically handling token refresh if the current token is expired or missing. This method encapsulates the complexity of different authentication flows and provides a simple interface for obtaining valid authorization credentials. The call fails closed: when a strategy is configured and requires authentication, you get a header or an AuthenticationException (TokenExpired, TokenInvalid or TokenRequestFailed), never a silent null. Callers should treat the exception as a failed API call and send nothing.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Services/AuthenticationService.php#L59)


<br />

#### Parameters

| Name             | Type                     | Description                                         |
| ---------------- | ------------------------ | --------------------------------------------------- |
| `$streamFactory` | `StreamFactoryInterface` | Stream factory for building authentication requests |
| `$requestSender` | `callable` &#124; `null` |                                                     |


<br />

#### Returns

`string` &#124; `null` — The authorization header value, or null when no authentication is configured or required


<br />

### sendAuthenticationRequest

```php
public function sendAuthenticationRequest(
    OpenFGA\Network\RequestContext $context,
    callable $requestSender,
): Psr\Http\Message\ResponseInterface

```

Send an authentication request using a pre-built RequestContext. Handles the complete lifecycle of authentication requests, including request building, sending, response handling, and telemetry tracking. This method provides a centralized point for all authentication-related HTTP operations.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Services/AuthenticationService.php#L122)


<br />

#### Parameters

| Name             | Type                                             | Description                        |
| ---------------- | ------------------------------------------------ | ---------------------------------- |
| `$context`       | [`RequestContext`](API-Network-RequestContext) | The authentication request context |
| `$requestSender` | `callable`                                       |                                    |


<br />

#### Returns

`Psr\Http\Message\ResponseInterface` — The authentication response
