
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

[View source code](https://github.com/evansims/openfga-php/blob/main/src/Observability-TelemetryEventListener.php)


<p><br /></p>

## Implements

- [`TelemetryEventListenerInterface`](TelemetryEventListenerInterface)


<p><br /></p>

## Related Classes

- [TelemetryEventListenerInterface](Observability-TelemetryEventListenerInterface) (interface)


<p><br /></p>

## Methods


<br />

### onHttpRequestSent

```php
public function onHttpRequestSent(OpenFGA\Events\HttpRequestSentEvent $event): void

```

Handle HTTP request sent events. Records telemetry data when an HTTP request is sent, including request method, URL, body size, and OpenFGA-specific context like operation, store ID, and model ID.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Observability-TelemetryEventListener.php#L29)


<br />

#### Parameters

| Name     | Type                                                     | Description                 |
| -------- | -------------------------------------------------------- | --------------------------- |
| `$event` | [`HttpRequestSentEvent`](Events-HttpRequestSentEvent) | The HTTP request sent event |


<br />

#### Returns

`void`


<br />

### onHttpResponseReceived

```php
public function onHttpResponseReceived(OpenFGA\Events\HttpResponseReceivedEvent $event): void

```

Handle HTTP response received events. Records telemetry data when an HTTP response is received, including response status, body size, and any exception information if the request failed.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Observability-TelemetryEventListener.php#L46)


<br />

#### Parameters

| Name     | Type                                                               | Description                      |
| -------- | ------------------------------------------------------------------ | -------------------------------- |
| `$event` | [`HttpResponseReceivedEvent`](Events-HttpResponseReceivedEvent) | The HTTP response received event |


<br />

#### Returns

`void`


<br />

### onOperationCompleted

```php
public function onOperationCompleted(OpenFGA\Events\OperationCompletedEvent $event): void

```

Handle operation completed events. Records telemetry data when an OpenFGA operation completes, including success status, operation context, and exception details if the operation failed.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Observability-TelemetryEventListener.php#L72)


<br />

#### Parameters

| Name     | Type                                                           | Description                   |
| -------- | -------------------------------------------------------------- | ----------------------------- |
| `$event` | [`OperationCompletedEvent`](Events-OperationCompletedEvent) | The operation completed event |


<br />

#### Returns

`void`


<br />

### onOperationStarted

```php
public function onOperationStarted(OpenFGA\Events\OperationStartedEvent $event): void

```

Handle operation started events. Records telemetry data when an OpenFGA operation begins, including operation type, store context, and model information.

[View source](https://github.com/evansims/openfga-php/blob/main/src/Observability-TelemetryEventListener.php#L94)


<br />

#### Parameters

| Name     | Type                                                       | Description                 |
| -------- | ---------------------------------------------------------- | --------------------------- |
| `$event` | [`OperationStartedEvent`](Events-OperationStartedEvent) | The operation started event |


<br />

#### Returns

`void`
