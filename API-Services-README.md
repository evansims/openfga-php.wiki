
[API Documentation](API-README) > Services

Business logic services that orchestrate between repositories and external systems.

**Total Components:** 20


<p><br /></p>

## Interfaces

| Name | Description |
|------|-------------|
| [`AssertionServiceInterface`](API-Services-AssertionServiceInterface) | Service interface for managing OpenFGA authorization model assertions. This service provides busi... |
| [`AuthenticationServiceInterface`](API-Services-AuthenticationServiceInterface) | Service interface for managing authentication in OpenFGA operations. This service abstracts authe... |
| [`AuthorizationServiceInterface`](API-Services-AuthorizationServiceInterface) | Service interface for authorization operations. This interface defines methods for all authorizat... |
| [`HttpServiceInterface`](API-Services-HttpServiceInterface) | Service for handling HTTP communication. This service abstracts HTTP operations from the Client c... |
| [`ModelServiceInterface`](API-Services-ModelServiceInterface) | Service interface for managing OpenFGA authorization models. This service provides business-focus... |
| [`RenewingAuthenticationServiceInterface`](API-Services-RenewingAuthenticationServiceInterface) | Authentication service that can replace a token the API refused. A token can be revoked before it... |
| [`StoreServiceInterface`](API-Services-StoreServiceInterface) | Service interface for high-level store operations. This interface provides a business-focused abs... |
| [`TelemetryServiceInterface`](API-Services-TelemetryServiceInterface) | Service interface for managing telemetry and observability in OpenFGA operations. This service pr... |
| [`TupleFilterServiceInterface`](API-Services-TupleFilterServiceInterface) | Service for filtering and deduplicating tuple operations. Use it before sending a write request s... |
| [`TupleServiceInterface`](API-Services-TupleServiceInterface) | Service interface for managing OpenFGA relationship tuples. This service provides business-focuse... |


<p><br /></p>

## Classes

| Name | Description |
|------|-------------|
| [`AssertionService`](API-Services-AssertionService) | Service implementation for managing OpenFGA authorization model assertions. Provides business-foc... |
| [`AuthenticationService`](API-Services-AuthenticationService) | Service implementation for managing authentication in OpenFGA operations. This service encapsulat... |
| [`AuthorizationService`](API-Services-AuthorizationService) | Service implementation for authorization operations. This service handles all authorization-relat... |
| [`EventAwareTelemetryService`](API-Services-EventAwareTelemetryService) | Event-aware telemetry service that emits domain events. This service extends the base TelemetrySe... |
| [`HttpService`](API-Services-HttpService) | Default implementation of HttpServiceInterface. This implementation delegates to RequestManager f... |
| [`ModelService`](API-Services-ModelService) | Service implementation for managing OpenFGA authorization models. Provides business-focused opera... |
| [`StoreService`](API-Services-StoreService) | Service implementation for high-level store operations. This service provides business-focused ab... |
| [`TelemetryService`](API-Services-TelemetryService) | Service implementation for managing telemetry and observability in OpenFGA operations. Provides a... |
| [`TupleFilterService`](API-Services-TupleFilterService) | Default implementation of TupleFilterServiceInterface. Deduplicates writes on the whole tuple key... |
| [`TupleService`](API-Services-TupleService) | Service implementation for managing OpenFGA relationship tuples. Provides business-focused operat... |

---

[← Back to API Documentation](API-README)
