
Event fired when an HTTP response is received from the OpenFGA API. This event contains both the request and response for complete telemetry tracking.

<details>
<summary><strong>Table of Contents</strong></summary>

- [Namespace](#namespace)
- [Source](#source)
- [Implements](#implements)
- [Methods](#methods)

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

[View source code](https://github.com/evansims/openfga-php/blob/main/src/Events-HttpResponseReceivedEvent.php)


<p><br /></p>

## Implements

- [`EventInterface`](EventInterface)


<p><br /></p>

## Methods


<br />

### getEventId

```php
public function getEventId(): string

```

Get the unique identifier for this event.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Events-AbstractEvent.php#L37)


<br />

#### Returns

`string` — A unique identifier for the event instance


<br />

### getEventType

```php
public function getEventType(): string

```

Get the name/type of this event.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Events-AbstractEvent.php#L43)


<br />

#### Returns

`string` — The event type identifier


<br />

### getException

```php
public function getException(): ?Throwable

```

[View source](https://github.com/evansims/openfga-php/blob/main/src/Events-HttpResponseReceivedEvent.php#L38)


<br />

#### Returns

`Throwable` &#124; `null`


<br />

### getModelId

```php
public function getModelId(): ?string

```

[View source](https://github.com/evansims/openfga-php/blob/main/src/Events-HttpResponseReceivedEvent.php#L43)


<br />

#### Returns

`string` &#124; `null`


<br />

### getOccurredAt

```php
public function getOccurredAt(): DateTimeImmutable

```

Get when this event occurred.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Events-AbstractEvent.php#L49)


<br />

#### Returns

`DateTimeImmutable` — The timestamp when the event was created


<br />

### getOperation

```php
public function getOperation(): string

```

[View source](https://github.com/evansims/openfga-php/blob/main/src/Events-HttpResponseReceivedEvent.php#L48)


<br />

#### Returns

`string`


<br />

### getPayload

```php
public function getPayload(): array

```

Get the event payload data.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Events-AbstractEvent.php#L55)


<br />

#### Returns

`array` — The event data


<br />

### getRequest

```php
public function getRequest(): Psr\Http\Message\RequestInterface

```

[View source](https://github.com/evansims/openfga-php/blob/main/src/Events-HttpResponseReceivedEvent.php#L53)


<br />

#### Returns

`Psr\Http\Message\RequestInterface`


<br />

### getResponse

```php
public function getResponse(): ?Psr\Http\Message\ResponseInterface

```

[View source](https://github.com/evansims/openfga-php/blob/main/src/Events-HttpResponseReceivedEvent.php#L58)


<br />

#### Returns

`Psr\Http\Message\ResponseInterface` &#124; `null`


<br />

### getStoreId

```php
public function getStoreId(): ?string

```

[View source](https://github.com/evansims/openfga-php/blob/main/src/Events-HttpResponseReceivedEvent.php#L63)


<br />

#### Returns

`string` &#124; `null`


<br />

### isPropagationStopped

```php
public function isPropagationStopped(): bool

```

Check if event propagation should be stopped.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Events-AbstractEvent.php#L61)


<br />

#### Returns

`bool` — True if propagation should be stopped


<br />

### isSuccessful

```php
public function isSuccessful(): bool

```

[View source](https://github.com/evansims/openfga-php/blob/main/src/Events-HttpResponseReceivedEvent.php#L68)


<br />

#### Returns

`bool`


<br />

### stopPropagation

```php
public function stopPropagation(): void

```

Stop event propagation to remaining listeners.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Events-AbstractEvent.php#L67)


<br />

#### Returns

`void`
