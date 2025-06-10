
**Total Components:** 3

## Subdirectories

| Directory | Description |
|-----------|-------------|
| [`Authentication`](./Authentication-README) | Authentication providers and token management for OpenFGA API access. |
| [`DI`](./DI-README) | Dependency injection container and service provider for framework integration. |
| [`Events`](./Events-README) | Event system for cross-cutting concerns like logging and metrics collection. |
| [`Exceptions`](./Exceptions-README) | Exception hierarchy for type-safe error handling throughout the SDK. |
| [`Integration`](./Integration-README) | Framework integration helpers and service providers. |
| [`Language`](./Language-README) | DSL parser and transformer for human-readable authorization models. |
| [`Models`](./Models-README) | Domain models representing OpenFGA entities like stores, tuples, and authorization models. |
| [`Network`](./Network-README) | HTTP client abstractions, retry strategies, and low-level networking components. |
| [`Observability`](./Observability-README) | Telemetry providers and monitoring integrations for operational visibility. |
| [`Repositories`](./Repositories-README) | Data access interfaces and implementations for managing OpenFGA resources. |
| [`Requests`](./Requests-README) | Request objects for all OpenFGA API operations. |
| [`Responses`](./Responses-README) | Response objects containing API results and metadata. |
| [`Results`](./Results-README) | Result pattern implementation for functional error handling without exceptions. |
| [`Schemas`](./Schemas-README) | JSON schema validation for ensuring data integrity and type safety. |
| [`Services`](./Services-README) | Business logic services that orchestrate between repositories and external systems. |
| [`Translation`](./Translation-README) | Internationalization support and message translation utilities. |

## Interfaces

| Name | Description |
|------|-------------|
| [`ClientInterface`](.-ClientInterface) | OpenFGA Client Interface for relationship-based access control operations. This interface defines... |

## Classes

| Name | Description |
|------|-------------|
| [`Client`](.-Client) | OpenFGA Client implementation for relationship-based access control operations. This client provi... |

## Enumerations

| Name | Description |
|------|-------------|
| [`Messages`](.-Messages) | Centralized message keys for all exception messages in the OpenFGA PHP SDK. This enum provides ty... |

