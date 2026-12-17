
[API Documentation](API-README) > Network

HTTP client abstractions, retry strategies, and low-level networking components.

**Total Components:** 19


<p><br /></p>

## Interfaces

| Name | Description |
|------|-------------|
| [`CircuitBreakerInterface`](API-Network-CircuitBreakerInterface) | Circuit breaker interface for preventing cascade failures in distributed systems. This interface ... |
| [`ConcurrentExecutorInterface`](API-Network-ConcurrentExecutorInterface) | Interface for concurrent task execution. This interface defines the contract for executing multip... |
| [`HttpClientInterface`](API-Network-HttpClientInterface) | HTTP client interface for sending HTTP requests. This interface abstracts the HTTP client impleme... |
| [`RequestContextInterface`](API-Network-RequestContextInterface) | Represents the context for an HTTP request to the OpenFGA API. This interface encapsulates all th... |
| [`RequestManagerInterface`](API-Network-RequestManagerInterface) | Manages HTTP requests and responses for OpenFGA API communication. This interface defines the cor... |
| [`RetryHandlerInterface`](API-Network-RetryHandlerInterface) | Retry handler interface for advanced HTTP request retry strategies. This interface defines the co... |
| [`RetryStrategyInterface`](API-Network-RetryStrategyInterface) | Interface for implementing retry strategies. This interface defines the contract for different re... |


<p><br /></p>

## Classes

| Name | Description |
|------|-------------|
| [`BatchRequestProcessor`](API-Network-BatchRequestProcessor) | Handles batch processing of write tuple requests. This class encapsulates the logic for processin... |
| [`CircuitBreaker`](API-Network-CircuitBreaker) | Circuit breaker implementation for preventing cascade failures in distributed systems. This class... |
| [`ExponentialBackoffRetryStrategy`](API-Network-ExponentialBackoffRetryStrategy) | Exponential backoff retry strategy implementation. This strategy implements exponential backoff w... |
| [`FiberConcurrentExecutor`](API-Network-FiberConcurrentExecutor) | Fiber-based concurrent executor implementation. This implementation uses PHP 8.1+ Fibers to execu... |
| [`ParallelTaskExecutor`](API-Network-ParallelTaskExecutor) | Executes tasks in parallel using the RequestManager infrastructure. This class provides a clean a... |
| [`PsrHttpClient`](API-Network-PsrHttpClient) | PSR-18 compliant HTTP client implementation. This implementation wraps any PSR-18 compatible HTTP... |
| [`RequestContext`](API-Network-RequestContext) | Implementation of request context for OpenFGA API operations. This class provides a concrete impl... |
| [`RequestManager`](API-Network-RequestManager) | Concrete implementation of HTTP request management for OpenFGA API communication. This class prov... |
| [`RequestManagerFactory`](API-Network-RequestManagerFactory) | Factory for creating RequestManager instances. This factory encapsulates the creation of RequestM... |
| [`RetryHandler`](API-Network-RetryHandler) | Concrete implementation of the retry handler using standard sleep delays. This final class provid... |
| [`SimpleConcurrentExecutor`](API-Network-SimpleConcurrentExecutor) | Simple concurrent executor implementation. This implementation provides a fallback for environmen... |


<p><br /></p>

## Enumerations

| Name | Description |
|------|-------------|
| [`RequestMethod`](API-Network-RequestMethod) | HTTP request methods supported by the OpenFGA API. This enum defines the specific HTTP methods us... |

---

[← Back to API Documentation](API-README)
