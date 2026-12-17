
**Total Components:** 6


<p><br /></p>

## Subdirectories

| Directory | Description |
|-----------|-------------|
| [`AuthZen`](./AuthZen-README) |  |
| [`Authentication`](./Authentication-README) | Authentication providers and token management for OpenFGA API access. |
| [`Context`](./Context-README) |  |
| [`Events`](./Events-README) | Event system for cross-cutting concerns like logging and metrics collection. |
| [`Exceptions`](./Exceptions-README) | Exception hierarchy for type-safe error handling throughout the SDK. |
| [`Integration`](./Integration-README) | Framework integration helpers and service providers. |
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


<p><br /></p>

## Interfaces

| Name | Description |
|------|-------------|
| [`ClientInterface`](.-ClientInterface) | OpenFGA Client Interface for relationship-based access control operations. This interface defines... |
| [`TransformerInterface`](.-TransformerInterface) | OpenFGA DSL Transformer Interface for authorization model conversions. This interface defines met... |


<p><br /></p>

## Classes

| Name | Description |
|------|-------------|
| [`Client`](.-Client) | OpenFGA Client implementation for relationship-based access control operations. This client provi... |
| [`Transformer`](.-Transformer) | OpenFGA DSL Transformer implementation for authorization model conversions. This class provides c... |


<p><br /></p>

## Enumerations

| Name | Description |
|------|-------------|
| [`Language`](.-Language) | Supported languages for OpenFGA SDK internationalization. This enum represents all available lang... |
| [`Messages`](.-Messages) | Centralized message keys for all exception messages in the OpenFGA PHP SDK. This enum provides ty... |

