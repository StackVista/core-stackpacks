Open **Entity events > Entities** to inspect reported entities and their relations.
Open an entity to inspect its reported metadata. The generic highlight shows incoming/outgoing connections, Configuration and optional Status. Technology-specific views require an optional specialization.
Keep reporting current entities periodically. Unrefreshed contributions expire after 15 minutes.

The log body is preserved in source Configuration. A nonempty `body.status` map
also enables source Status; this convention does not set component health.

Follow the [entity-event protocol](https://opentelemetry.io/docs/specs/otel/entities/entity-events/).
Each state reports the complete description and outgoing relationship set.
Omitting relationships clears the set.
