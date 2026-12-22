# Trace Data Limits

Sematext Tracing sets limits on trace data to maintain stable processing. The traces receiver checks incoming spans against these limits, then drops or truncates the data that exceeds them, as described for each limit below.

## Trace

| Property            | Limit  | When exceeded |
|---------------------|--------|---------------|
| Spans per trace     | 2,000  | Spans after the first 2,000 are dropped |

The limit applies to the spans of one trace that arrive in a single export request. Spans of the same trace sent in separate requests are checked separately.

## Spans

| Property                 | Limit       | When exceeded |
|--------------------------|-------------|---------------|
| Span name length         | 256 bytes   | The span is dropped |
| Attributes per span      | 64          | Attributes over the limit are dropped (see below) |
| Attribute key length     | 256 bytes   | The attribute is dropped |
| Attribute value length   | 4,096 bytes | The value is truncated and ends with `…` |
| Past timestamp (max age) | 30 days     | The span is dropped |
| Future timestamp offset  | 3 days      | The span is dropped |

Lengths are counted in bytes of UTF-8 text, so a name or value with non-ASCII characters reaches the limit with fewer characters. A truncated value is cut on a character boundary, and the `…` marker counts toward the 4,096 bytes.

The timestamp limits apply to both the start and the end time of a span, measured from the time the receiver gets it.

When a span has more than 64 attributes, the receiver keeps the attributes Sematext Tracing uses for its views first, then the remaining ones in alphabetical key order up to the limit. The attributes kept first are:

- HTTP: `http.request.method`, `http.method`, `http.route`, `url.path`, `http.target`, `url.full`, `http.url`, `http.host`, `http.response.status_code`, `http.status_code`
- Database and messaging: `db.system.name`, `db.system`, `messaging.destination.name`, `messaging.system`
- Remote services: `peer.service`, `server.address`, `net.peer.name`, `rpc.system`, `rpc.service`, `rpc.method`, `aws.service`, `gcp.service`, `azure.service`, `faas.name`, `faas.trigger`, `graphql.operation.name`, `ws.protocol`, `ws.url`
- Errors: every attribute whose key starts with `exception.` or `error.`

## Span Events and Links

Sematext Tracing doesn't limit span events, span links, or their attributes. The OpenTelemetry SDK applies its own limits before export: by default it keeps 128 events and 128 links per span, and 128 attributes per event and per link. You can change these with the `OTEL_SPAN_EVENT_COUNT_LIMIT`, `OTEL_SPAN_LINK_COUNT_LIMIT`, `OTEL_EVENT_ATTRIBUTE_COUNT_LIMIT` and `OTEL_LINK_ATTRIBUTE_COUNT_LIMIT` environment variables.

## Daily Span Limit

Each Tracing App has a daily span limit: the one set in the App settings, or the plan's default when none is set. When an App reaches 90% of the limit, Sematext sends a notification. Once the limit is reached, new spans are rejected until 00:00 UTC: the OTLP endpoint answers `429` with a `Retry-After` header on HTTP, or `RESOURCE_EXHAUSTED` on gRPC. See [Cost Optimization](/docs/tracing/cost-optimization/) for ways to send fewer spans.

## Request Size

Limits on the size of a single export request are described in [Managed OTLP Endpoint](/docs/guide/managed-otlp-endpoint/).

## Behavior on Limit Violations

Data dropped by these limits is not stored. The **Span Details** panel shows the number of dropped attributes, events, and links for each span. The counts include:

- Attributes the receiver dropped because of the attribute key length or attributes per span limit.
- Attributes, events, and links the OpenTelemetry SDK dropped before export, as reported by the SDK.

Spans dropped because of the spans per trace, span name length, or timestamp limits are not counted in the Tracing App.
