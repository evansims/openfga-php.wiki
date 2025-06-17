
[API Documentation](..-README) > Observability

Telemetry providers and monitoring integrations for operational visibility.

**Total Components:** 5


<p><br /></p>

## Interfaces

| Name | Description |
|------|-------------|
| [`TelemetryEventListenerInterface`](.-TelemetryEventListenerInterface) | Interface for event listeners that forward domain events to telemetry providers. This interface d... |
| [`TelemetryInterface`](.-TelemetryInterface) | Interface for OpenTelemetry integration in the OpenFGA SDK. This interface provides methods for i... |


<p><br /></p>

## Classes

| Name | Description |
|------|-------------|
| [`OpenTelemetryProvider`](.-OpenTelemetryProvider) | OpenTelemetry implementation for OpenFGA SDK observability. This class provides comprehensive tel... |
| [`TelemetryEventListener`](.-TelemetryEventListener) | Event listener that forwards domain events to the telemetry provider. This decouples business log... |
| [`TelemetryFactory`](.-TelemetryFactory) | Factory for creating telemetry providers with OpenTelemetry integration. This factory provides co... |

