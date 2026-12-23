
[API Documentation](API-README) > Services

Business logic services that orchestrate between repositories and external systems.

**Total Components:** 20


<p><br /></p>

## Interfaces

| Name | Description |
|------|-------------|
| [`AssertionServiceInterface`](API-Services-AssertionServiceInterface) | Service interface for managing OpenFGA authorization model assertions. |
| [`AuthenticationServiceInterface`](API-Services-AuthenticationServiceInterface) | Service interface for managing authentication in OpenFGA operations. |
| [`AuthorizationServiceInterface`](API-Services-AuthorizationServiceInterface) | Service interface for authorization operations. |
| [`HttpServiceInterface`](API-Services-HttpServiceInterface) | Service for handling HTTP communication. |
| [`ModelServiceInterface`](API-Services-ModelServiceInterface) | Service interface for managing OpenFGA authorization models. |
| [`RenewingAuthenticationServiceInterface`](API-Services-RenewingAuthenticationServiceInterface) | Authentication service that can replace a token the API refused. |
| [`StoreServiceInterface`](API-Services-StoreServiceInterface) | Service interface for high-level store operations. |
| [`TelemetryServiceInterface`](API-Services-TelemetryServiceInterface) | Service interface for managing telemetry and observability in OpenFGA operations. |
| [`TupleFilterServiceInterface`](API-Services-TupleFilterServiceInterface) | Service for filtering and deduplicating tuple operations. |
| [`TupleServiceInterface`](API-Services-TupleServiceInterface) | Service interface for managing OpenFGA relationship tuples. |


<p><br /></p>

## Classes

| Name | Description |
|------|-------------|
| [`AssertionService`](API-Services-AssertionService) | Service implementation for managing OpenFGA authorization model assertions. |
| [`AuthenticationService`](API-Services-AuthenticationService) | Service implementation for managing authentication in OpenFGA operations. |
| [`AuthorizationService`](API-Services-AuthorizationService) | Service implementation for authorization operations. |
| [`EventAwareTelemetryService`](API-Services-EventAwareTelemetryService) | Event-aware telemetry service that emits domain events. |
| [`HttpService`](API-Services-HttpService) | Default implementation of HttpServiceInterface. |
| [`ModelService`](API-Services-ModelService) | Service implementation for managing OpenFGA authorization models. |
| [`StoreService`](API-Services-StoreService) | Service implementation for high-level store operations. |
| [`TelemetryService`](API-Services-TelemetryService) | Service implementation for managing telemetry and observability in OpenFGA operations. |
| [`TupleFilterService`](API-Services-TupleFilterService) | Default implementation of TupleFilterServiceInterface. |
| [`TupleService`](API-Services-TupleService) | Service implementation for managing OpenFGA relationship tuples. |

---

[← Back to API Documentation](API-README)
