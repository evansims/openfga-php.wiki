
Base interface for all domain events. Events represent something significant that happened in the domain. They are immutable value objects that capture the facts about what occurred.

<details>
<summary><strong>Table of Contents</strong></summary>

- [Namespace](#namespace)
- [Source](#source)
- [Methods](#methods)

- [`getEventId()`](#geteventid)
  - [`getEventType()`](#geteventtype)
  - [`getOccurredAt()`](#getoccurredat)
  - [`getPayload()`](#getpayload)
  - [`isPropagationStopped()`](#ispropagationstopped)
  - [`stopPropagation()`](#stoppropagation)

</details>


<p><br /></p>

## Namespace

`OpenFGA\Events`


<p><br /></p>

## Source

[View source code](https://github.com/evansims/openfga-php/blob/main/src/Events-EventInterface.php)


<p><br /></p>

## Methods


<br />

### getEventId

```php
public function getEventId(): string

```

Get the unique identifier for this event.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Events-EventInterface.php#L22)


<br />

#### Returns

`string` — A unique identifier for the event instance


<br />

### getEventType

```php
public function getEventType(): string

```

Get the name/type of this event.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Events-EventInterface.php#L29)


<br />

#### Returns

`string` — The event type identifier


<br />

### getOccurredAt

```php
public function getOccurredAt(): DateTimeImmutable

```

Get when this event occurred.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Events-EventInterface.php#L36)


<br />

#### Returns

`DateTimeImmutable` — The timestamp when the event was created


<br />

### getPayload

```php
public function getPayload(): array<string, mixed>

```

Get the event payload data.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Events-EventInterface.php#L43)


<br />

#### Returns

`array&lt;`string`, `mixed`&gt;` — The event data


<br />

### isPropagationStopped

```php
public function isPropagationStopped(): bool

```

Check if event propagation should be stopped.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Events-EventInterface.php#L50)


<br />

#### Returns

`bool` — True if propagation should be stopped


<br />

### stopPropagation

```php
public function stopPropagation(): void

```

Stop event propagation to remaining listeners.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Events-EventInterface.php#L55)


<br />

#### Returns

`void`
