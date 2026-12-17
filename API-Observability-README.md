
[API Documentation](API-README) > Observability

Telemetry providers and monitoring integrations for operational visibility.

**Total Components:** 5


<p><br /></p>

## Interfaces

| Name | Description |
|------|-------------|
| [`TelemetryEventListenerInterface`](API-Observability-TelemetryEventListenerInterface) | Interface for event listeners that forward domain events to telemetry providers. This interface d... |
| [`TelemetryInterface`](API-Observability-TelemetryInterface) | Interface for OpenTelemetry integration in the OpenFGA SDK. This interface provides methods for i... |


<p><br /></p>

## Classes

| Name | Description |
|------|-------------|
| [`OpenTelemetryProvider`](API-Observability-OpenTelemetryProvider) | OpenTelemetry implementation for OpenFGA SDK observability. This class provides comprehensive tel... |
| [`TelemetryEventListener`](API-Observability-TelemetryEventListener) | Event listener that forwards domain events to the telemetry provider. This decouples business log... |
| [`TelemetryFactory`](API-Observability-TelemetryFactory) | Factory for creating telemetry providers with OpenTelemetry integration. This factory provides co... |

---

[← Back to API Documentation](API-README)
