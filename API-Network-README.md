
[API Documentation](API-README) > Network

HTTP client abstractions, retry strategies, and low-level networking components.

**Total Components:** 16


<p><br /></p>

## Interfaces

| Name | Description |
|------|-------------|
| [`CircuitBreakerInterface`](API-Network-CircuitBreakerInterface) | Circuit breaker interface for preventing cascade failures in distributed systems. |
| [`ConcurrentExecutorInterface`](API-Network-ConcurrentExecutorInterface) | Interface for concurrent task execution. |
| [`HttpClientInterface`](API-Network-HttpClientInterface) | HTTP client interface for sending HTTP requests. |
| [`RequestContextInterface`](API-Network-RequestContextInterface) | Represents the context for an HTTP request to the OpenFGA API. |
| [`RequestManagerInterface`](API-Network-RequestManagerInterface) | Manages HTTP requests and responses for OpenFGA API communication. |
| [`RetryHandlerInterface`](API-Network-RetryHandlerInterface) | Retry handler interface for advanced HTTP request retry strategies. |
| [`RetryStrategyInterface`](API-Network-RetryStrategyInterface) | Interface for implementing retry strategies. |


<p><br /></p>

## Classes

| Name | Description |
|------|-------------|
| [`CircuitBreaker`](API-Network-CircuitBreaker) | Circuit breaker implementation for preventing cascade failures in distributed systems. |
| [`ExponentialBackoffRetryStrategy`](API-Network-ExponentialBackoffRetryStrategy) | Exponential backoff retry strategy implementation. |
| [`FiberConcurrentExecutor`](API-Network-FiberConcurrentExecutor) | Fiber-based concurrent executor implementation. |
| [`PsrHttpClient`](API-Network-PsrHttpClient) | PSR-18 compliant HTTP client implementation. |
| [`RequestContext`](API-Network-RequestContext) | Implementation of request context for OpenFGA API operations. |
| [`RequestManager`](API-Network-RequestManager) | Concrete implementation of HTTP request management for OpenFGA API communication. |
| [`RetryHandler`](API-Network-RetryHandler) | Concrete implementation of the retry handler using standard sleep delays. |
| [`SimpleConcurrentExecutor`](API-Network-SimpleConcurrentExecutor) | Simple concurrent executor implementation. |


<p><br /></p>

## Enumerations

| Name | Description |
|------|-------------|
| [`RequestMethod`](API-Network-RequestMethod) | HTTP request methods supported by the OpenFGA API. |

---

[← Back to API Documentation](API-README)
