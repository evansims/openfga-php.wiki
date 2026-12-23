
Event fired when an HTTP response is received from the OpenFGA API.

This event contains both the request and response for complete telemetry tracking. The request shows the values of the Authorization, Proxy-Authorization and Cookie headers as '[redacted]'.

<details>
<summary><strong>Table of Contents</strong></summary>

- [Namespace](#namespace)
- [Source](#source)
- [Implements](#implements)
- [Methods](#methods)
  - [Constructor](#constructor)
  - [`getEventId()`](#geteventid)
  - [`getEventType()`](#geteventtype)
  - [`getException()`](#getexception)
  - [`getModelId()`](#getmodelid)
  - [`getOccurredAt()`](#getoccurredat)
  - [`getOperation()`](#getoperation)
  - [`getPayload()`](#getpayload)
  - [`getRequest()`](#getrequest)
  - [`getResponse()`](#getresponse)
  - [`getStoreId()`](#getstoreid)
  - [`isPropagationStopped()`](#ispropagationstopped)
  - [`isSuccessful()`](#issuccessful)
  - [`stopPropagation()`](#stoppropagation)

</details>


<p><br /></p>

## Namespace

`OpenFGA\Events`


<p><br /></p>

## Source

[View source code](https://github.com/evansims/openfga-php/blob/main/src/Events/HttpResponseReceivedEvent.php)


<p><br /></p>

## Implements

- [`EventInterface`](API-Events-EventInterface)


<p><br /></p>

## Methods

### Constructor

```php
public function __construct(
    RequestInterface $request,
    ResponseInterface|null $response = null,
    Throwable|null $exception = null,
    string $operation = '',
    string|null $storeId = null,
    string|null $modelId = null,
)
```

Create a new HTTP response received event.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Events/HttpResponseReceivedEvent.php#L38)


<br />

#### Parameters

| Name         | Type                                               | Description                                                     |
| ------------ | -------------------------------------------------- | --------------------------------------------------------------- |
| `$request`   | `Psr\Http\Message\RequestInterface`                | The HTTP request that was sent; the event keeps a redacted copy |
| `$response`  | `Psr\Http\Message\ResponseInterface` &#124; `null` | The HTTP response received (null if exception occurred)         |
| `$exception` | `Throwable` &#124; `null`                          | The exception if the request failed                             |
| `$operation` | `string`                                           | The OpenFGA operation name (for example, 'check', 'write')      |
| `$storeId`   | `string` &#124; `null`                             | The store ID for the operation                                  |
| `$modelId`   | `string` &#124; `null`                             | The model ID for the operation                                  |


<br />

#### Throws

- `InvalidArgumentException` — If the PSR-7 implementation rejects a redacted header


<br />

### getEventId

```php
public function getEventId(): string
```

Get the unique identifier for this event.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Events/AbstractEvent.php#L40)


<br />

#### Returns

`string` — A unique identifier for the event instance


<br />

### getEventType

```php
public function getEventType(): string
```

Get the name/type of this event.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Events/AbstractEvent.php#L49)


<br />

#### Returns

`string` — The event type identifier


<br />

### getException

```php
public function getException(): Throwable|null
```

Get the exception if the request failed.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Events/HttpResponseReceivedEvent.php#L66)


<br />

#### Returns

`Throwable` &#124; `null` — The exception or null if the request succeeded


<br />

### getModelId

```php
public function getModelId(): string|null
```

Get the model ID for the operation.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Events/HttpResponseReceivedEvent.php#L76)


<br />

#### Returns

`string` &#124; `null` — The model ID or null if not applicable


<br />

### getOccurredAt

```php
public function getOccurredAt(): DateTimeImmutable
```

Get when this event occurred.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Events/AbstractEvent.php#L58)


<br />

#### Returns

`DateTimeImmutable` — The timestamp when the event was created


<br />

### getOperation

```php
public function getOperation(): string
```

Get the OpenFGA operation name.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Events/HttpResponseReceivedEvent.php#L86)


<br />

#### Returns

`string` — The operation name (for example, 'check', 'write', 'read')


<br />

### getPayload

```php
public function getPayload(): array
```

Get the event payload data.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Events/AbstractEvent.php#L67)


<br />

#### Returns

`array`&lt;`string`, `mixed`&gt; — The event data


<br />

### getRequest

```php
public function getRequest(): RequestInterface
```

Get the HTTP request that was sent.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Events/HttpResponseReceivedEvent.php#L96)


<br />

#### Returns

`Psr\Http\Message\RequestInterface` — The PSR-7 request, with '[redacted]' in place of credential header values


<br />

### getResponse

```php
public function getResponse(): ResponseInterface|null
```

Get the HTTP response received.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Events/HttpResponseReceivedEvent.php#L106)


<br />

#### Returns

`Psr\Http\Message\ResponseInterface` &#124; `null` — The PSR-7 response object or null if an exception occurred


<br />

### getStoreId

```php
public function getStoreId(): string|null
```

Get the store ID for the operation.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Events/HttpResponseReceivedEvent.php#L116)


<br />

#### Returns

`string` &#124; `null` — The store ID or null if not applicable


<br />

### isPropagationStopped

```php
public function isPropagationStopped(): bool
```

Check if event propagation should be stopped.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Events/AbstractEvent.php#L76)


<br />

#### Returns

`bool` — True if propagation should be stopped


<br />

### isSuccessful

```php
public function isSuccessful(): bool
```

Check if the HTTP request was successful.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Events/HttpResponseReceivedEvent.php#L126)


<br />

#### Returns

`bool` — True if no exception occurred, false otherwise


<br />

### stopPropagation

```php
public function stopPropagation(): void
```

Stop event propagation to remaining listeners.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Events/AbstractEvent.php#L85)


<br />

#### Returns

`void`
