title: Trace Sampling
description: Configure sampling strategies for OpenTelemetry tracing

## Trace Sampling

Sampling helps control the volume of traces sent to Sematext Cloud, reducing costs and performance overhead while maintaining visibility into your application's behavior.

## Why Sampling?

- Cost Management: Reduce the amount of trace data stored and processed
- Performance: Lower overhead on your application
- Network Traffic: Reduce bandwidth usage between your app and Sematext
- Focus on Important Data: Sample strategically to capture relevant traces

## Sampling Strategies

### Always On (Development)

Sample all traces - useful for development and debugging:

```bash
export OTEL_TRACES_SAMPLER=always_on
```

Use when:

- Developing and testing
- Debugging specific issues
- Low traffic environments

### Always Off

Disable all tracing:

```bash
export OTEL_TRACES_SAMPLER=always_off
```

Use when:

- Temporarily disabling tracing
- Feature flags for tracing control

### Parent-Based Sampling (Default)

Every OpenTelemetry SDK defaults to `parentbased_always_on`: a service that starts a trace records it, and a service that receives a request follows the caller's decision. Set it explicitly to override a different value elsewhere:

```bash
export OTEL_TRACES_SAMPLER=parentbased_always_on
```

`parentbased_always_off` drops every trace this service starts, while still recording requests whose caller sampled them.

### Parent-Based Ratio (Production)

Keep a fraction of the traces this service starts, and follow the caller's decision for the rest. A trace is then either complete or absent:

```bash
# Keep 10% of traces
export OTEL_TRACES_SAMPLER=parentbased_traceidratio
export OTEL_TRACES_SAMPLER_ARG=0.1

# Keep 1% of traces
export OTEL_TRACES_SAMPLER=parentbased_traceidratio
export OTEL_TRACES_SAMPLER_ARG=0.01
```

`OTEL_TRACES_SAMPLER_ARG` is a ratio from `0` to `1`. Without it, the ratio is `1.0` (keep everything).

Use when:

- Production environments
- High-traffic applications
- Microservices, where every service must keep or drop the same traces

### Trace ID Ratio

`traceidratio` applies the ratio to every span, ignoring the caller's decision:

```bash
export OTEL_TRACES_SAMPLER=traceidratio
export OTEL_TRACES_SAMPLER_ARG=0.1
```

The decision comes from the trace ID, so services with the same ratio agree. Services with different ratios do not, and produce traces with missing spans. Use `traceidratio` only for a single service, or when every service uses the same ratio. Otherwise use `parentbased_traceidratio`.

!!! note
    OpenTelemetry is standardizing consistent probability sampling, which records the sampling threshold in the W3C `tracestate` header (`ot=th:...`) so services with different ratios still produce complete traces. The specification is in Development status. See [TraceState: Probability Sampling](https://opentelemetry.io/docs/specs/otel/trace/tracestate-probability-sampling/).

## SDK-Specific Configuration

### Java

```bash
# Via environment variables
export OTEL_TRACES_SAMPLER=parentbased_traceidratio
export OTEL_TRACES_SAMPLER_ARG=0.1

# Via system properties
java -javaagent:opentelemetry-javaagent.jar \
  -Dotel.traces.sampler=parentbased_traceidratio \
  -Dotel.traces.sampler.arg=0.1 \
  -jar your-app.jar
```

### Python

```python
from opentelemetry import trace
from opentelemetry.sdk.trace import TracerProvider
from opentelemetry.sdk.trace.sampling import ParentBasedTraceIdRatio

# Keep 10% of traces, follow the caller's decision otherwise
tracer_provider = TracerProvider(
    sampler=ParentBasedTraceIdRatio(0.1)
)
trace.set_tracer_provider(tracer_provider)
```

### Node.js

```javascript
const { NodeSDK } = require('@opentelemetry/sdk-node');
const {
  ParentBasedSampler,
  TraceIdRatioBasedSampler,
} = require('@opentelemetry/sdk-trace-base');

const sdk = new NodeSDK({
  // Keep 10% of traces, follow the caller's decision otherwise
  sampler: new ParentBasedSampler({ root: new TraceIdRatioBasedSampler(0.1) }),
  // ... other configuration
});
```

### Go

```go
import (
    "go.opentelemetry.io/otel/sdk/trace"
)

tp := trace.NewTracerProvider(
    // Keep 10% of traces, follow the caller's decision otherwise
    trace.WithSampler(trace.ParentBased(trace.TraceIDRatioBased(0.1))),
    // ... other options
)
```

### .NET

```csharp
using OpenTelemetry.Trace;

builder.Services.AddOpenTelemetry()
    .WithTracing(tracing => tracing
        // Keep 10% of traces, follow the caller's decision otherwise
        .SetSampler(new ParentBasedSampler(new TraceIdRatioBasedSampler(0.1)))
        // ... other configuration
    );
```

### Ruby

```ruby
require 'opentelemetry/sdk'

OpenTelemetry::SDK.configure do |c|
  c.use_all
end

# Keep 10% of traces, follow the caller's decision otherwise
samplers = OpenTelemetry::SDK::Trace::Samplers
OpenTelemetry.tracer_provider.sampler =
  samplers.parent_based(root: samplers.trace_id_ratio_based(0.1))
```

The Ruby SDK also reads `OTEL_TRACES_SAMPLER` and `OTEL_TRACES_SAMPLER_ARG`, which need no code.

## Custom Sampling Logic

A custom sampler decides when a span starts, so it can use the span name, kind and the attributes the instrumentation sets at start (HTTP method, route, path). It cannot see the outcome: status, errors and duration are not known yet. To keep traces by outcome, use [tail sampling](#tail-sampling).

### Sample by Endpoint

Drop health checks, keep half of the critical endpoints, and 1% of everything else (Node.js):

```javascript
const { NodeSDK } = require('@opentelemetry/sdk-node');
const {
  ParentBasedSampler,
  TraceIdRatioBasedSampler,
  SamplingDecision,
} = require('@opentelemetry/sdk-trace-base');

const critical = new TraceIdRatioBasedSampler(0.5);
const everythingElse = new TraceIdRatioBasedSampler(0.01);

class EndpointSampler {
  shouldSample(context, traceId, spanName, spanKind, attributes, links) {
    // Stable HTTP semantic conventions use url.path; older instrumentations set http.target
    const path = attributes['url.path'] ?? attributes['http.target'] ?? '';
    if (path === '/health') {
      return { decision: SamplingDecision.NOT_RECORD };
    }
    const sampler = path.startsWith('/api/critical') ? critical : everythingElse;
    return sampler.shouldSample(context, traceId, spanName, spanKind, attributes, links);
  }

  toString() {
    return 'EndpointSampler';
  }
}

const sdk = new NodeSDK({
  // Apply the endpoint rules only where a trace starts; follow the caller's decision otherwise
  sampler: new ParentBasedSampler({ root: new EndpointSampler() }),
});
```

Delegating to `TraceIdRatioBasedSampler` instead of calling `Math.random()` keeps the decision tied to the trace ID, so it is the same for every span of a trace.

## Sampling Best Practices

### Development Environment
- Use `always_on` for complete visibility
- No sampling during debugging
- Enable all trace levels

### Staging Environment
- Use moderate sampling (10-50%)
- Test sampling configuration
- Validate sampling decisions

### Production Environment
- Start with conservative sampling (1-10%)
- Adjust based on:
  - Traffic volume
  - Cost constraints
  - Performance impact
- Monitor sampling effectiveness

### High-Traffic Services
- Very low sampling rates (0.1-1%)
- Focus on error traces
- Sample critical operations at higher rates

## Sampling Recommendations by Traffic

| Requests/sec | Recommended Sampling | Rationale |
|--------------|---------------------|-----------|
| < 10 | 100% (always_on) | Capture everything |
| 10-100 | 50-100% | High visibility needed |
| 100-1,000 | 10-50% | Balance visibility and volume |
| 1,000-10,000 | 1-10% | Reduce overhead |
| > 10,000 | 0.1-1% | Minimize impact |

## Head vs Tail Sampling

### Head Sampling

- Decision made when the trace starts
- Configured in your application with the samplers above
- Lower overhead
- Cannot keep a trace because it failed or was slow

### Tail Sampling

- Decision made after the trace completes
- Can keep every error trace and every slow trace, and a fraction of the rest
- Runs in an [OpenTelemetry Collector](https://opentelemetry.io/docs/collector/) between your services and Sematext
- Requires more infrastructure

Sematext Cloud stores the spans it receives and does not sample them. To use tail sampling, run the OpenTelemetry Collector (the contrib distribution includes the `tail_sampling` processor), set your services to `parentbased_always_on` so they send every trace to it, and export from the Collector to the [managed OTLP endpoint](/docs/guide/managed-otlp-endpoint/):

```yaml
receivers:
  otlp:
    protocols:
      http:
      grpc:

processors:
  tail_sampling:
    decision_wait: 10s
    policies:
      # A trace is kept if any policy matches
      - name: errors
        type: status_code
        status_code:
          status_codes: [ERROR]
      - name: slow
        type: latency
        latency:
          threshold_ms: 1000
      - name: baseline
        type: probabilistic
        probabilistic:
          sampling_percentage: 10
  batch:

exporters:
  otlphttp:
    endpoint: https://otlp-receiver.sematext.com  # EU: https://otlp-receiver.eu.sematext.com
    headers:
      X-API-TOKEN: <your-tracing-app-token>

service:
  pipelines:
    traces:
      receivers: [otlp]
      processors: [tail_sampling, batch]
      exporters: [otlphttp]
```

Every span of a trace must reach the same Collector instance. With more than one instance, put a first tier of Collectors in front that uses the `loadbalancing` exporter with `routing_key: traceID`.

## Monitoring Sampling Effectiveness

### Check Sampling Rate

Monitor actual sampling rate in your application:

```javascript
// Track sampling decisions
let totalRequests = 0;
let sampledRequests = 0;

// In your instrumentation
totalRequests++;
if (span.isRecording()) {
  sampledRequests++;
}

// Log sampling rate periodically
console.log(`Sampling rate: ${(sampledRequests/totalRequests * 100).toFixed(2)}%`);
```

### Validate Coverage

Ensure important operations are being sampled:

- Error traces captured
- Critical business transactions included
- Performance outliers detected

## Troubleshooting Sampling

### No Traces Appearing
- Check sampling isn't set to `always_off`
- Verify sampling rate isn't too low
- Ensure parent-based sampling isn't blocking child spans

### Too Many Traces
- Reduce sampling rate
- Check for sampling configuration in multiple places
- Verify environment variables are being applied

### Inconsistent Sampling
- Use parent-based sampling for distributed systems
- Ensure all services use compatible sampling strategies
- Check for sampling overrides in code

## Next Steps

- [Configure your SDKs](/docs/tracing/sdks/)
- [Monitor trace volume](/docs/tracing/reports/overview/)
- [Optimize costs with advanced strategies](/docs/tracing/cost-optimization/)
- [Set up alerts](/docs/tracing/alerts/creating-alerts/)
- [Troubleshooting Guide](/docs/tracing/troubleshooting/)

## Related Documentation

- [Sematext Tracing quick start](/docs/tracing/#quick-start)
- [OpenTelemetry SDKs](/docs/tracing/sdks/)
- [Creating a Tracing App](/docs/tracing/create-tracing-app/)