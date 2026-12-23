
Simple event dispatcher implementation.

Manages event listeners and dispatches events to registered handlers. Supports event propagation control for stoppable events.

<details>
<summary><strong>Table of Contents</strong></summary>

- [Namespace](#namespace)
- [Source](#source)
- [Implements](#implements)
- [Related Classes](#related-classes)
- [Methods](#methods)
  - [`addListener()`](#addlistener)
  - [`dispatch()`](#dispatch)
  - [`getListeners()`](#getlisteners)
  - [`hasListeners()`](#haslisteners)
  - [`removeListeners()`](#removelisteners)

</details>


<p><br /></p>

## Namespace

`OpenFGA\Events`


<p><br /></p>

## Source

[View source code](https://github.com/evansims/openfga-php/blob/main/src/Events/EventDispatcher.php)


<p><br /></p>

## Implements

- [`EventDispatcherInterface`](API-Events-EventDispatcherInterface)


<p><br /></p>

## Related Classes

- [EventDispatcherInterface](API-Events-EventDispatcherInterface) (interface)


<p><br /></p>

## Methods

### addListener

```php
public function addListener(string $eventType, callable $listener): void
```

Register an event listener for a specific event type.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Events/EventDispatcher.php#L28)


<br />

#### Parameters

| Name         | Type                     | Description                                             |
| ------------ | ------------------------ | ------------------------------------------------------- |
| `$eventType` | `string`                 | The class name or identifier of the event to listen for |
| `$listener`  | `callable(object): void` | The callable to invoke when the event is dispatched     |


<br />

#### Returns

`void`


<br />

### dispatch

```php
public function dispatch(OpenFGA\Events\EventInterface $event): void
```

Dispatch an event to all registered listeners.

Calls all listeners registered for the given event's type. If an event is stoppable and a listener stops propagation, remaining listeners will not be called.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Events/EventDispatcher.php#L41)


<br />

#### Parameters

| Name     | Type                                  | Description           |
| -------- | ------------------------------------- | --------------------- |
| `$event` | [`EventInterface`](API-Events-EventInterface) | The event to dispatch |


<br />

#### Returns

`void`


<br />

### getListeners

```php
public function getListeners(string $eventType): array<callable(object): void>
```

Get all registered listeners for a specific event type.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Events/EventDispatcher.php#L63)


<br />

#### Parameters

| Name         | Type     | Description                         |
| ------------ | -------- | ----------------------------------- |
| `$eventType` | `string` | The event type to get listeners for |


<br />

#### Returns

`array`&lt;`callable(object): void`&gt; — Array of listeners for the event type


<br />

### hasListeners

```php
public function hasListeners(string $eventType): bool
```

Check if there are any listeners for a specific event type.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Events/EventDispatcher.php#L72)


<br />

#### Parameters

| Name         | Type     | Description             |
| ------------ | -------- | ----------------------- |
| `$eventType` | `string` | The event type to check |


<br />

#### Returns

`bool` — True if there are listeners, false otherwise


<br />

### removeListeners

```php
public function removeListeners(string $eventType): void
```

Remove all listeners for a specific event type.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Events/EventDispatcher.php#L81)


<br />

#### Parameters

| Name         | Type     | Description                           |
| ------------ | -------- | ------------------------------------- |
| `$eventType` | `string` | The event type to clear listeners for |


<br />

#### Returns

`void`
