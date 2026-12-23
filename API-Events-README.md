
[API Documentation](API-README) > Events

Event system for cross-cutting concerns like logging and metrics collection.

**Total Components:** 7


<p><br /></p>

## Interfaces

| Name | Description |
|------|-------------|
| [`EventDispatcherInterface`](API-Events-EventDispatcherInterface) | Event dispatcher interface for handling domain events. |
| [`EventInterface`](API-Events-EventInterface) | Base interface for all domain events. |


<p><br /></p>

## Classes

| Name | Description |
|------|-------------|
| [`EventDispatcher`](API-Events-EventDispatcher) | Simple event dispatcher implementation. |
| [`HttpRequestSentEvent`](API-Events-HttpRequestSentEvent) | Event fired when an HTTP request is sent to the OpenFGA API. |
| [`HttpResponseReceivedEvent`](API-Events-HttpResponseReceivedEvent) | Event fired when an HTTP response is received from the OpenFGA API. |
| [`OperationCompletedEvent`](API-Events-OperationCompletedEvent) | Event fired when a high-level operation completes. |
| [`OperationStartedEvent`](API-Events-OperationStartedEvent) | Event fired when a high-level operation starts. |

---

[← Back to API Documentation](API-README)
