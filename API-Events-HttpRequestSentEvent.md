
Event fired when an HTTP request is sent to the OpenFGA API. This event contains the outgoing request details for telemetry and debugging. It never carries credentials: both the request and the payload show the values of the Authorization, Proxy-Authorization and Cookie headers as &#039;[redacted]&#039;.

<details>
<summary><strong>Table of Contents</strong></summary>

- [Namespace](#namespace)
- [Source](#source)
- [Implements](#implements)
- [Methods](#methods)

- [`getEventId()`](#geteventid)
  - [`getEventType()`](#geteventtype)
  - [`getModelId()`](#getmodelid)
  - [`getOccurredAt()`](#getoccurredat)
  - [`getOperation()`](#getoperation)
  - [`getPayload()`](#getpayload)
  - [`getRequest()`](#getrequest)
  - [`getStoreId()`](#getstoreid)
  - [`isPropagationStopped()`](#ispropagationstopped)
  - [`stopPropagation()`](#stoppropagation)

</details>


<p><br /></p>

## Namespace

`OpenFGA\Events`


<p><br /></p>

## Source

[View source code](https://github.com/evansims/openfga-php/blob/main/src/Events/HttpRequestSentEvent.php)


<p><br /></p>

## Implements

- [`EventInterface`](API-Events-EventInterface)


<p><br /></p>

## Methods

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

### getModelId

```php
public function getModelId(): string|null

```

Get the model ID for the operation.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Events/HttpRequestSentEvent.php#L59)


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

[View source](https://github.com/evansims/openfga-php/blob/main/src/Events/HttpRequestSentEvent.php#L69)


<br />

#### Returns

`string` — The operation name (for example, &#039;check&#039;, &#039;write&#039;, &#039;read&#039;)


<br />

### getPayload

```php
public function getPayload(): array

```

Get the event payload data.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Events/AbstractEvent.php#L67)


<br />

#### Returns

`array` — The event data


<br />

### getRequest

```php
public function getRequest(): RequestInterface

```

Get the HTTP request being sent.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Events/HttpRequestSentEvent.php#L79)


<br />

#### Returns

[`RequestInterface`](API-Requests-RequestInterface) — The PSR-7 request, with &#039;[redacted]&#039; in place of credential header values


<br />

### getStoreId

```php
public function getStoreId(): string|null

```

Get the store ID for the operation.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Events/HttpRequestSentEvent.php#L89)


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

### stopPropagation

```php
public function stopPropagation(): void

```

Stop event propagation to remaining listeners.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Events/AbstractEvent.php#L85)


<br />

#### Returns

`void`
