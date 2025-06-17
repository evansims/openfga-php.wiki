
Event fired when an HTTP request is sent to the OpenFGA API. This event contains the outgoing request details for telemetry and debugging.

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

[View source code](https://github.com/evansims/openfga-php/blob/main/src/Events-HttpRequestSentEvent.php)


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

### getModelId

```php
public function getModelId(): ?string

```

[View source](https://github.com/evansims/openfga-php/blob/main/src/Events-HttpRequestSentEvent.php#L33)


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

[View source](https://github.com/evansims/openfga-php/blob/main/src/Events-HttpRequestSentEvent.php#L38)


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

[View source](https://github.com/evansims/openfga-php/blob/main/src/Events-HttpRequestSentEvent.php#L43)


<br />

#### Returns

`Psr\Http\Message\RequestInterface`


<br />

### getStoreId

```php
public function getStoreId(): ?string

```

[View source](https://github.com/evansims/openfga-php/blob/main/src/Events-HttpRequestSentEvent.php#L48)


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

### stopPropagation

```php
public function stopPropagation(): void

```

Stop event propagation to remaining listeners.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Events-AbstractEvent.php#L67)


<br />

#### Returns

`void`
