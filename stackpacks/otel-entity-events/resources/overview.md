# OpenTelemetry entity events

Turn [OpenTelemetry entity events](https://opentelemetry.io/docs/specs/otel/entities/entity-events/)
into topology, using OTLP logs named `entity.state` and `entity.delete`.
Any entity type gets a generic view with metadata, incoming/outgoing connections,
source Configuration and optional Status.

The complete log body is available in Configuration. Scalar entity descriptions
become searchable tags within the pack's limits. Each state replaces its outgoing
relationship set; an empty or omitted set clears the connections.

This experimental pack requires the matching platform and receiving collector.
The OpenTelemetry entity-event specification is in Development. Sync restart
recovery and independent publisher ownership remain experimental.

See [entity identity](https://opentelemetry.io/docs/specs/otel/entities/)
and the [log data model](https://opentelemetry.io/docs/specs/otel/logs/data-model/)
for the underlying protocol concepts.
