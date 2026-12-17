
Event listener that forwards domain events to the telemetry provider. This decouples business logic from telemetry by using events to communicate what happened without the business logic needing to know about telemetry.

<details>
<summary><strong>Table of Contents</strong></summary>

- [Namespace](#namespace)
- [Source](#source)
- [Implements](#implements)
- [Related Classes](#related-classes)
- [Methods](#methods)

- [`onHttpRequestSent()`](#onhttprequestsent)
  - [`onHttpResponseReceived()`](#onhttpresponsereceived)
  - [`onOperationCompleted()`](#onoperationcompleted)
  - [`onOperationStarted()`](#onoperationstarted)

</details>


<p><br /></p>

## Namespace

`OpenFGA\Observability`


<p><br /></p>

## Source

[View source code](https://github.com/evansims/openfga-php/blob/main/src/Observability/TelemetryEventListener.php)


<p><br /></p>

## Implements

- [`TelemetryEventListenerInterface`](API-Observability-TelemetryEventListenerInterface)


<p><br /></p>

## Related Classes

- [TelemetryEventListenerInterface](API-Observability-TelemetryEventListenerInterface) (interface)


<p><br /></p>

## Methods

### onHttpRequestSent

```php
public function onHttpRequestSent(OpenFGA\Events\HttpRequestSentEvent $event): void

```

Handle HTTP request sent events. Records telemetry data when an HTTP request is sent, including request method, URL, body size, and OpenFGA-specific context like operation, store ID, and model ID.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Observability/TelemetryEventListener.php#L33)


<br />

#### Parameters

| Name     | Type                                                        | Description                 |
| -------- | ----------------------------------------------------------- | --------------------------- |
| `$event` | [`HttpRequestSentEvent`](API-Events-HttpRequestSentEvent) | The HTTP request sent event |


<br />

#### Returns

`void`


<br />

### onHttpResponseReceived

```php
public function onHttpResponseReceived(OpenFGA\Events\HttpResponseReceivedEvent $event): void

```

Handle HTTP response received events. Records telemetry data when an HTTP response is received, including response status, body size, and any exception information if the request failed.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Observability/TelemetryEventListener.php#L50)


<br />

#### Parameters

| Name     | Type                                                                  | Description                      |
| -------- | --------------------------------------------------------------------- | -------------------------------- |
| `$event` | [`HttpResponseReceivedEvent`](API-Events-HttpResponseReceivedEvent) | The HTTP response received event |


<br />

#### Returns

`void`


<br />

### onOperationCompleted

```php
public function onOperationCompleted(OperationCompletedEvent $event): void

```

Record nothing for the end of an operation. The `openfga.{operation}` span that TelemetryInterface::startOperation() starts, and TelemetryInterface::endOperation() ends, covers the operation, so the SDK&#039;s listener records no span of its own for this event.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Observability/TelemetryEventListener.php#L82)


<br />

#### Parameters

| Name     | Type                      | Description                   |
| -------- | ------------------------- | ----------------------------- |
| `$event` | `OperationCompletedEvent` | The operation completed event |


<br />

#### Returns

`void`


<br />

### onOperationStarted

```php
public function onOperationStarted(OperationStartedEvent $event): void

```

Record nothing for the start of an operation. The `openfga.{operation}` span that TelemetryInterface::startOperation() starts covers the operation, so the SDK&#039;s listener records no span of its own for this event.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Observability/TelemetryEventListener.php#L95)


<br />

#### Parameters

| Name     | Type                    | Description                 |
| -------- | ----------------------- | --------------------------- |
| `$event` | `OperationStartedEvent` | The operation started event |


<br />

#### Returns

`void`
