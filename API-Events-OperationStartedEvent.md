
Event fired when a high-level operation starts.

This event tracks business operations like check, expand, writeTuples, etc.

<details>
<summary><strong>Table of Contents</strong></summary>

- [Namespace](#namespace)
- [Source](#source)
- [Implements](#implements)
- [Methods](#methods)
  - [Constructor](#constructor)
  - [`getContext()`](#getcontext)
  - [`getEventId()`](#geteventid)
  - [`getEventType()`](#geteventtype)
  - [`getModelId()`](#getmodelid)
  - [`getOccurredAt()`](#getoccurredat)
  - [`getOperation()`](#getoperation)
  - [`getPayload()`](#getpayload)
  - [`getStoreId()`](#getstoreid)
  - [`isPropagationStopped()`](#ispropagationstopped)
  - [`stopPropagation()`](#stoppropagation)

</details>


<p><br /></p>

## Namespace

`OpenFGA\Events`


<p><br /></p>

## Source

[View source code](https://github.com/evansims/openfga-php/blob/main/src/Events/OperationStartedEvent.php)


<p><br /></p>

## Implements

- [`EventInterface`](API-Events-EventInterface)


<p><br /></p>

## Methods

### Constructor

```php
public function __construct(
    string $operation,
    ?string $storeId = null,
    ?string $modelId = null,
    array<string, mixed> $context = [],
)
```

Create a new operation started event.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Events/OperationStartedEvent.php#L22)


<br />

#### Parameters

| Name         | Type                             | Description                                                |
| ------------ | -------------------------------- | ---------------------------------------------------------- |
| `$operation` | `string`                         | The OpenFGA operation name (for example, 'check', 'write') |
| `$storeId`   | `string` &#124; `null`           | The store ID for the operation, or null if not applicable  |
| `$modelId`   | `string` &#124; `null`           | The model ID for the operation, or null if not applicable  |
| `$context`   | `array`&lt;`string`, `mixed`&gt; | Attributes recorded with the operation, by name            |


<br />

### getContext

```php
public function getContext(): array<string, mixed>
```

[View source](https://github.com/evansims/openfga-php/blob/main/src/Events/OperationStartedEvent.php#L39)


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

### getModelId

```php
public function getModelId(): string|null
```

Get the model ID for the operation.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Events/OperationStartedEvent.php#L49)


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

[View source](https://github.com/evansims/openfga-php/blob/main/src/Events/OperationStartedEvent.php#L59)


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

### getStoreId

```php
public function getStoreId(): string|null
```

Get the store ID for the operation.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Events/OperationStartedEvent.php#L69)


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
