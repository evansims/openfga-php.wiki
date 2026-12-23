
Default implementation of HttpServiceInterface.

This implementation delegates to RequestManager for actual HTTP operations, providing a clean abstraction layer between the Client and network concerns. It emits events for telemetry and observability without direct coupling.

<details>
<summary><strong>Table of Contents</strong></summary>

- [Namespace](#namespace)
- [Source](#source)
- [Implements](#implements)
- [Related Classes](#related-classes)
- [Methods](#methods)
  - [Constructor](#constructor)
  - [`getLastRequest()`](#getlastrequest)
  - [`getLastResponse()`](#getlastresponse)
  - [`send()`](#send)

</details>


<p><br /></p>

## Namespace

`OpenFGA\Services`


<p><br /></p>

## Source

[View source code](https://github.com/evansims/openfga-php/blob/main/src/Services/HttpService.php)


<p><br /></p>

## Implements

- [`HttpServiceInterface`](API-Services-HttpServiceInterface)


<p><br /></p>

## Related Classes

- [HttpServiceInterface](API-Services-HttpServiceInterface) (interface)


<p><br /></p>

## Methods

### Constructor

```php
public function __construct(
    RequestManagerInterface $requestManager,
    EventDispatcherInterface|null $eventDispatcher = null,
    int $maxResponseBytes = 16777216,
)
```

Create a new HttpService instance.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Services/HttpService.php#L95)


<br />

#### Parameters

| Name                | Type                                                                              | Description                                                                                                                                                                                  |
| ------------------- | --------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `$requestManager`   | [`RequestManagerInterface`](API-Network-RequestManagerInterface)                | The request manager for handling HTTP operations                                                                                                                                             |
| `$eventDispatcher`  | [`EventDispatcherInterface`](API-Events-EventDispatcherInterface) &#124; `null` | Optional event dispatcher for telemetry events                                                                                                                                               |
| `$maxResponseBytes` | `positive-int`                                                                    | Largest body to read, in bytes (for example 1048576); an operation whose answers are always small has a lower ceiling of its own, and a streamed list of objects answered with 200 is exempt |


<br />

### getLastRequest

```php
public function getLastRequest(): ?Psr\Http\Message\RequestInterface
```

Get the last HTTP request sent.

Returns the most recent HTTP request this service sent, useful for debugging and error reporting. A call that fails before its request is sent, such as one whose authentication fails while the request is built, leaves it as it was. The returned request shows `[redacted]` in place of credential headers, so it is for inspection and not for sending again. A token request to an identity provider is never recorded here.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Services/HttpService.php#L106)


<br />

#### Returns

`Psr\Http\Message\RequestInterface` &#124; `null` — The last request sent, or null if none has been sent


<br />

### getLastResponse

```php
public function getLastResponse(): ?Psr\Http\Message\ResponseInterface
```

Get the HTTP response to the last request sent.

Returns the response to the request that getLastRequest() returns, useful for debugging and error reporting. A response with an error status, or with a body over the size limit, is still recorded. When that request got no response, for example because the connection failed, this is null. A call that fails before its request is sent leaves getLastRequest() and getLastResponse() as they were. A token request to an identity provider, and its response, are never recorded here.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Services/HttpService.php#L115)


<br />

#### Returns

`Psr\Http\Message\ResponseInterface` &#124; `null` — The response to the last request sent, or null if it got none


<br />

### send

```php
public function send(OpenFGA\Requests\RequestInterface $request): Psr\Http\Message\ResponseInterface
```

Send an HTTP request.

Sends a request to the OpenFGA API and returns the response. This method handles all HTTP-level concerns including authentication, retries, and error handling. A response body larger than the configured limit fails with a NetworkException (NetworkError::Unexpected) whose context message names the limit; a streamed list of objects answered with 200 is exempt.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Services/HttpService.php#L129)


<br />

#### Parameters

| Name       | Type                                                  | Description                 |
| ---------- | ----------------------------------------------------- | --------------------------- |
| `$request` | [`RequestInterface`](API-Requests-RequestInterface) | The OpenFGA request to send |


<br />

#### Returns

`Psr\Http\Message\ResponseInterface` — The HTTP response


<br />

#### Throws

- [`ClientThrowable`](API-Exceptions-ClientThrowable) — If request processing fails
- `InvalidArgumentException` — If request parameters are invalid
- `JsonException` — If request serialization fails
- `Throwable` — If an unexpected error occurs
- [`NetworkException`](API-Exceptions-NetworkException) — For network-related errors
