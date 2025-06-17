
Default implementation of HttpServiceInterface. This implementation delegates to RequestManager for actual HTTP operations, providing a clean abstraction layer between the Client and network concerns. It emits events for telemetry and observability without direct coupling.

<details>
<summary><strong>Table of Contents</strong></summary>

- [Namespace](#namespace)
- [Source](#source)
- [Implements](#implements)
- [Related Classes](#related-classes)
- [Methods](#methods)

- [`getLastRequest()`](#getlastrequest)
  - [`getLastResponse()`](#getlastresponse)
  - [`send()`](#send)

</details>


<p><br /></p>

## Namespace

`OpenFGA\Services`


<p><br /></p>

## Source

[View source code](https://github.com/evansims/openfga-php/blob/main/src/Services-HttpService.php)


<p><br /></p>

## Implements

- [`HttpServiceInterface`](HttpServiceInterface)


<p><br /></p>

## Related Classes

- [HttpServiceInterface](Services-HttpServiceInterface) (interface)


<p><br /></p>

## Methods


<br />

### getLastRequest

```php
public function getLastRequest(): ?Psr\Http\Message\RequestInterface

```

Get the last HTTP request sent. Returns the most recent HTTP request sent by this service, useful for debugging and error reporting.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Services-HttpService.php#L52)


<br />

#### Returns

`Psr\Http\Message\RequestInterface` &#124; `null` — The last request, or null if no requests sent


<br />

### getLastResponse

```php
public function getLastResponse(): ?Psr\Http\Message\ResponseInterface

```

Get the last HTTP response received. Returns the most recent HTTP response received by this service, useful for debugging and error reporting.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Services-HttpService.php#L61)


<br />

#### Returns

`Psr\Http\Message\ResponseInterface` &#124; `null` — The last response, or null if no responses received


<br />

### send

```php
public function send(OpenFGA\Requests\RequestInterface $request): Psr\Http\Message\ResponseInterface

```

Send an HTTP request. Sends a request to the OpenFGA API and returns the response. This method handles all HTTP-level concerns including authentication, retries, and error handling.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Services-HttpService.php#L75)


<br />

#### Parameters

| Name       | Type                                               | Description                 |
| ---------- | -------------------------------------------------- | --------------------------- |
| `$request` | [`RequestInterface`](Requests-RequestInterface) | The OpenFGA request to send |


<br />

#### Returns

`Psr\Http\Message\ResponseInterface` — The HTTP response
