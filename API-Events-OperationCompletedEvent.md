
Event fired when a high-level operation completes. This event tracks the completion of business operations with success/failure information.

<details>
<summary><strong>Table of Contents</strong></summary>

- [Namespace](#namespace)
- [Source](#source)
- [Implements](#implements)
- [Methods](#methods)

- [`getContext()`](#getcontext)
  - [`getEventId()`](#geteventid)
  - [`getEventType()`](#geteventtype)
  - [`getException()`](#getexception)
  - [`getModelId()`](#getmodelid)
  - [`getOccurredAt()`](#getoccurredat)
  - [`getOperation()`](#getoperation)
  - [`getPayload()`](#getpayload)
  - [`getResult()`](#getresult)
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

[View source code](https://github.com/evansims/openfga-php/blob/main/src/Events/OperationCompletedEvent.php)


<p><br /></p>

## Implements

- [`EventInterface`](API-Events-EventInterface)


<p><br /></p>

## Methods

### getContext

```php
public function getContext(): array<string, mixed>

```

[View source](https://github.com/evansims/openfga-php/blob/main/src/Events/OperationCompletedEvent.php#L50)


<br />

#### Returns

`array`&lt;`string`, `mixed`&gt;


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

Get the exception if the operation failed.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Events/OperationCompletedEvent.php#L60)


<br />

#### Returns

`Throwable` &#124; `null` — The exception or null if the operation succeeded


<br />

### getModelId

```php
public function getModelId(): string|null

```

Get the model ID for the operation.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Events/OperationCompletedEvent.php#L70)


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

[View source](https://github.com/evansims/openfga-php/blob/main/src/Events/OperationCompletedEvent.php#L80)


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

### getResult

```php
public function getResult(): mixed

```

Get the result of the operation.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Events/OperationCompletedEvent.php#L90)


<br />

#### Returns

`mixed` — The operation result (typically a Response object) or null if failed


<br />

### getStoreId

```php
public function getStoreId(): string|null

```

Get the store ID for the operation.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Events/OperationCompletedEvent.php#L100)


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

Check if the operation completed successfully.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Events/OperationCompletedEvent.php#L110)


<br />

#### Returns

`bool` — True if the operation succeeded, false otherwise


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
