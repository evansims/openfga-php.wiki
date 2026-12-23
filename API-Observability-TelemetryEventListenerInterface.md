
Interface for event listeners that forward domain events to telemetry providers.

This interface defines the contract for handling telemetry-related events throughout the OpenFGA client lifecycle, enabling observability without tightly coupling business logic to telemetry concerns.

<details>
<summary><strong>Table of Contents</strong></summary>

- [Namespace](#namespace)
- [Source](#source)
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

[View source code](https://github.com/evansims/openfga-php/blob/main/src/Observability/TelemetryEventListenerInterface.php)


<p><br /></p>

## Related Classes

- [TelemetryEventListener](API-Observability-TelemetryEventListener) (implementation)


<p><br /></p>

## Methods

### onHttpRequestSent

```php
public function onHttpRequestSent(HttpRequestSentEvent $event): void
```

Handle HTTP request sent events.

Records telemetry data when an HTTP request is sent, including request method, URL, body size, and OpenFGA-specific context like operation, store ID, and model ID.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Observability/TelemetryEventListenerInterface.php#L27)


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
public function onHttpResponseReceived(HttpResponseReceivedEvent $event): void
```

Handle HTTP response received events.

Records telemetry data when an HTTP response is received, including response status, body size, and any exception information if the request failed.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Observability/TelemetryEventListenerInterface.php#L38)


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

Handle operation completed events.

The `openfga.{operation}` span that TelemetryInterface::startOperation() starts, and TelemetryInterface::endOperation() ends, covers the operation, so the SDK's listener records no span for this event. Your own listener may use it, for example to log the operation's outcome.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Observability/TelemetryEventListenerInterface.php#L50)


<br />

#### Parameters

| Name     | Type                                                              | Description                   |
| -------- | ----------------------------------------------------------------- | ----------------------------- |
| `$event` | [`OperationCompletedEvent`](API-Events-OperationCompletedEvent) | The operation completed event |


<br />

#### Returns

`void`


<br />

### onOperationStarted

```php
public function onOperationStarted(OperationStartedEvent $event): void
```

Handle operation started events.

The `openfga.{operation}` span that TelemetryInterface::startOperation() starts covers the operation, so the SDK's listener records no span for this event. Your own listener may use it, for example to log that the operation began.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Observability/TelemetryEventListenerInterface.php#L62)


<br />

#### Parameters

| Name     | Type                                                          | Description                 |
| -------- | ------------------------------------------------------------- | --------------------------- |
| `$event` | [`OperationStartedEvent`](API-Events-OperationStartedEvent) | The operation started event |


<br />

#### Returns

`void`
