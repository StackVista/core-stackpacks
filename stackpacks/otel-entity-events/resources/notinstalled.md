Install only with the matching experimental platform and collector.
Configure an entity-event producer to send OTLP logs through the topology connector.

Producers must report `entity.type` and `entity.id` according to the
[OpenTelemetry entity-event specification](https://opentelemetry.io/docs/specs/otel/entities/entity-events/).
No technology-specific mapping is required.
