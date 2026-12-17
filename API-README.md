
**Total Components:** 6


<p><br /></p>

## Subdirectories

| Directory | Description |
|-----------|-------------|
| [`AuthZen`](API-AuthZen-README) |  |
| [`Authentication`](API-Authentication-README) | Authentication providers and token management for OpenFGA API access. |
| [`Context`](API-Context-README) |  |
| [`Events`](API-Events-README) | Event system for cross-cutting concerns like logging and metrics collection. |
| [`Exceptions`](API-Exceptions-README) | Exception hierarchy for type-safe error handling throughout the SDK. |
| [`Integration`](API-Integration-README) | Framework integration helpers and service providers. |
| [`Models`](API-Models-README) | Domain models representing OpenFGA entities like stores, tuples, and authorization models. |
| [`Network`](API-Network-README) | HTTP client abstractions, retry strategies, and low-level networking components. |
| [`Observability`](API-Observability-README) | Telemetry providers and monitoring integrations for operational visibility. |
| [`Repositories`](API-Repositories-README) | Data access interfaces and implementations for managing OpenFGA resources. |
| [`Requests`](API-Requests-README) | Request objects for all OpenFGA API operations. |
| [`Responses`](API-Responses-README) | Response objects containing API results and metadata. |
| [`Results`](API-Results-README) | Result pattern implementation for functional error handling without exceptions. |
| [`Schemas`](API-Schemas-README) | JSON schema validation for ensuring data integrity and type safety. |
| [`Services`](API-Services-README) | Business logic services that orchestrate between repositories and external systems. |
| [`Translation`](API-Translation-README) | Internationalization support and message translation utilities. |


<p><br /></p>

## Interfaces

| Name | Description |
|------|-------------|
| [`ClientInterface`](API-ClientInterface) | OpenFGA Client Interface for relationship-based access control operations. This interface defines... |
| [`TransformerInterface`](API-TransformerInterface) | OpenFGA DSL Transformer Interface for authorization model conversions. This interface defines met... |


<p><br /></p>

## Classes

| Name | Description |
|------|-------------|
| [`Client`](API-Client) | OpenFGA Client implementation for relationship-based access control operations. This client provi... |
| [`Transformer`](API-Transformer) | OpenFGA DSL Transformer implementation for authorization model conversions. This class provides c... |


<p><br /></p>

## Enumerations

| Name | Description |
|------|-------------|
| [`Language`](API-Language) | Supported languages for OpenFGA SDK internationalization. This enum represents all available lang... |
| [`Messages`](API-Messages) | Centralized message keys for all exception messages in the OpenFGA PHP SDK. This enum provides ty... |

