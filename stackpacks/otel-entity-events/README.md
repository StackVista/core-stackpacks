# OpenTelemetry entity events

Local Hack Week experiment on `hack-entity-events`. This pack requires the
experimental platform and collector support for `entityIdentifier`, relation
`iterateOver`, explicit `setId` and complete relationship-set replacement with
`REPLACE` or clearing with `DELETE`.

The [OpenTelemetry entity-event specification](https://opentelemetry.io/docs/specs/otel/entities/entity-events/)
is in Development. This experiment implements the `entity.state` / `entity.delete`
profile with `relationship.type` on relationship descriptors.

## Generic input and presentation

Send OTLP logs with `eventName` set to `entity.state` or `entity.delete`.
Attributes contain `entity.type` and a nonempty `entity.id` map of strings.
State events may contain a complete `entity.description` map and an
`entity.relationships` list. Each relationship contains `entity.type`, `entity.id`
and `relationship.type`. No entity-type or relationship-type registration is
needed in this pack.

Identity is a readable URN containing the entity type and sorted, escaped
identifying attributes. Descriptions, agents and datasources do not change it.
These identities are separate from existing Kubernetes StackPack identities.

Top-level scalar description values become tags automatically. Eligible keys are
1–128 characters and their string values are at most 1,024 characters. If more
than 64 entries qualify, none are promoted, avoiding an arbitrary changing subset;
`otel.entity.description.tags-limited:true` marks that case. The complete
description, including nested or oversized values, remains in Configuration.
Required identity, status-availability and StackPack tags win description
collisions. Resource `service.name`, when supplied, becomes `otel.entity.producer`.
Keep documents in the body rather than in tags.

Configuration always contains `entity: {type, id, description}` and `body`.
Map, list, text, numeric and boolean bodies retain their types; an absent body is
`null`. This requires the matching collector body-preservation change. Byte bodies
retain the collector's existing behavior: JSON objects are decoded, otherwise
bytes become text. No application-specific body schema is required.
A nonempty map at `body.status` becomes source Status and enables its drawer.
Omitted or non-map status clears it. Status does not determine component health.

Display names prefer description `name`, then `<type>.name`, body `metadata.name`,
an identifying `<type>.name`, then the canonical identifier.

**Entity events > Entities** has an entity-type filter. Generic highlights show
identity, tags, Configuration and incoming/outgoing neighbor tables. Domain
sections belong in an optional specialization; `otel-entity-events-kubernetes`
contains the local pod/namespace views and Kubernetes naming fallbacks.

## Lifecycle

Each state replaces description, body and status. Publish current entities on
startup and periodically. Both mappings expire after 15 minutes;
`entity.report.interval` does not dynamically change that expiry.
A new state replaces its complete outgoing relation set. Empty or omitted
`entity.relationships` clears it. An identity-only `entity.delete` deletes the
component contribution and clears its outgoing set. Invalid relationship sets
retain the previous valid set; older sets are ignored while Sync retains its
ordering state.

The relation mapping evaluates `setId` once per record using the entity identity.
It is independent of `output.sourceId` and cannot reference `item`. `REPLACE`
reconciles the complete list; `DELETE` clears the set without evaluating its
members. The receiving protocol also supports component sets, although this pack
creates and deletes each component individually.

Set ownership includes the mapping, explicit set identity and fixed receiver
publisher `demo-observer`. Sync membership and ordering are in memory. Collector
restarts retain replacement behavior while Sync stays running; after a Sync
restart, omitted old relations may remain until reconciliation or expiry.
Overlapping independent publishers, durable restart recovery and per-entity
payload-size limits require further work before production use.

## Validation

The receiving collector's tests read this pack's actual CEL and controlled
fixtures through `ENTITY_EVENTS_STACKPACK_DIR` and `ENTITY_EVENTS_FIXTURE_DIR`.
Server validation and test deployment exercise the platform import path.
No monitors or metric bindings are installed.

## References and artwork

- [Entity events](https://opentelemetry.io/docs/specs/otel/entities/entity-events/)
- [Entities and identity](https://opentelemetry.io/docs/specs/otel/entities/)
- [OTLP log data model](https://opentelemetry.io/docs/specs/otel/logs/data-model/)

The unmodified OpenTelemetry logo and icon come from the
[OpenTelemetry website artwork](https://github.com/open-telemetry/opentelemetry.io/tree/main/static/img/logos)
and [CNCF artwork](https://github.com/cncf/artwork/tree/main/projects/opentelemetry).
OpenTelemetry and its logo are trademarks of The Linux Foundation. Their use
identifies the supported protocol and does not imply endorsement.
