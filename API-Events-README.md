
[API Documentation](..-README) > Events

Event system for cross-cutting concerns like logging and metrics collection.

**Total Components:** 7


<p><br /></p>

## Interfaces

| Name | Description |
|------|-------------|
| [`EventDispatcherInterface`](.-EventDispatcherInterface) | Event dispatcher interface for handling domain events. The event dispatcher decouples event publi... |
| [`EventInterface`](.-EventInterface) | Base interface for all domain events. Events represent something significant that happened in the... |


<p><br /></p>

## Classes

| Name | Description |
|------|-------------|
| [`EventDispatcher`](.-EventDispatcher) | Simple event dispatcher implementation. Manages event listeners and dispatches events to register... |
| [`HttpRequestSentEvent`](.-HttpRequestSentEvent) | Event fired when an HTTP request is sent to the OpenFGA API. This event contains the outgoing req... |
| [`HttpResponseReceivedEvent`](.-HttpResponseReceivedEvent) | Event fired when an HTTP response is received from the OpenFGA API. This event contains both the ... |
| [`OperationCompletedEvent`](.-OperationCompletedEvent) | Event fired when a high-level operation completes. This event tracks the completion of business o... |
| [`OperationStartedEvent`](.-OperationStartedEvent) | Event fired when a high-level operation starts. This event tracks business operations like check,... |

