
[API Documentation](API-README) > Events

Event system for cross-cutting concerns like logging and metrics collection.

**Total Components:** 7


<p><br /></p>

## Interfaces

| Name | Description |
|------|-------------|
| [`EventDispatcherInterface`](API-Events-EventDispatcherInterface) | Event dispatcher interface for handling domain events. The event dispatcher decouples event publi... |
| [`EventInterface`](API-Events-EventInterface) | Base interface for all domain events. Events represent something significant that happened in the... |


<p><br /></p>

## Classes

| Name | Description |
|------|-------------|
| [`EventDispatcher`](API-Events-EventDispatcher) | Simple event dispatcher implementation. Manages event listeners and dispatches events to register... |
| [`HttpRequestSentEvent`](API-Events-HttpRequestSentEvent) | Event fired when an HTTP request is sent to the OpenFGA API. This event contains the outgoing req... |
| [`HttpResponseReceivedEvent`](API-Events-HttpResponseReceivedEvent) | Event fired when an HTTP response is received from the OpenFGA API. This event contains both the ... |
| [`OperationCompletedEvent`](API-Events-OperationCompletedEvent) | Event fired when a high-level operation completes. This event tracks the completion of business o... |
| [`OperationStartedEvent`](API-Events-OperationStartedEvent) | Event fired when a high-level operation starts. This event tracks business operations like check,... |

---

[← Back to API Documentation](API-README)
