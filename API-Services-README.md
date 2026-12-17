
[API Documentation](..-README) > Services

Business logic services that orchestrate between repositories and external systems.

**Total Components:** 19


<p><br /></p>

## Interfaces

| Name | Description |
|------|-------------|
| [`AssertionServiceInterface`](.-AssertionServiceInterface) | Service interface for managing OpenFGA authorization model assertions. This service provides busi... |
| [`AuthenticationServiceInterface`](.-AuthenticationServiceInterface) | Service interface for managing authentication in OpenFGA operations. This service abstracts authe... |
| [`AuthorizationServiceInterface`](.-AuthorizationServiceInterface) | Service interface for authorization operations. This interface defines methods for all authorizat... |
| [`HttpServiceInterface`](.-HttpServiceInterface) | Service for handling HTTP communication. This service abstracts HTTP operations from the Client c... |
| [`ModelServiceInterface`](.-ModelServiceInterface) | Service interface for managing OpenFGA authorization models. This service provides business-focus... |
| [`StoreServiceInterface`](.-StoreServiceInterface) | Service interface for high-level store operations. This interface provides a business-focused abs... |
| [`TelemetryServiceInterface`](.-TelemetryServiceInterface) | Service interface for managing telemetry and observability in OpenFGA operations. This service pr... |
| [`TupleFilterServiceInterface`](.-TupleFilterServiceInterface) | Service for filtering and deduplicating tuple operations. Use it before sending a write request s... |
| [`TupleServiceInterface`](.-TupleServiceInterface) | Service interface for managing OpenFGA relationship tuples. This service provides business-focuse... |


<p><br /></p>

## Classes

| Name | Description |
|------|-------------|
| [`AssertionService`](.-AssertionService) | Service implementation for managing OpenFGA authorization model assertions. Provides business-foc... |
| [`AuthenticationService`](.-AuthenticationService) | Service implementation for managing authentication in OpenFGA operations. This service encapsulat... |
| [`AuthorizationService`](.-AuthorizationService) | Service implementation for authorization operations. This service handles all authorization-relat... |
| [`EventAwareTelemetryService`](.-EventAwareTelemetryService) | Event-aware telemetry service that emits domain events. This service extends the base TelemetrySe... |
| [`HttpService`](.-HttpService) | Default implementation of HttpServiceInterface. This implementation delegates to RequestManager f... |
| [`ModelService`](.-ModelService) | Service implementation for managing OpenFGA authorization models. Provides business-focused opera... |
| [`StoreService`](.-StoreService) | Service implementation for high-level store operations. This service provides business-focused ab... |
| [`TelemetryService`](.-TelemetryService) | Service implementation for managing telemetry and observability in OpenFGA operations. Provides a... |
| [`TupleFilterService`](.-TupleFilterService) | Default implementation of TupleFilterServiceInterface. Deduplicates writes on the whole tuple key... |
| [`TupleService`](.-TupleService) | Service implementation for managing OpenFGA relationship tuples. Provides business-focused operat... |

