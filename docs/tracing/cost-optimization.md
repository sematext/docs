title: Tracing Cost Optimization
description: How Sematext Tracing is billed, and how to send fewer spans without losing the traces you need

## Tracing Cost Optimization

Sematext Tracing bills by the number of **spans** you send. It does not bill by bytes or by trace size. That simplifies cost control: the only lever that changes your bill is how many spans reach Sematext. This guide shows where those spans come from, how to cut the ones you don't need, and how to put a hard cap on spending.

## How Tracing Is Billed

Each Tracing App is on a plan, and the plan sets three things:

- **Included spans per day.** Spans up to this volume are covered by the plan price.
- **Retention.** How many days spans are kept. Every span in the App gets the same retention.
- **Overage rate.** Spans above the included daily volume cost a price per million. Higher tiers have lower rates.

Plans come in Basic, Standard and Pro tiers. Larger tiers include more spans per day and offer longer retention. See [sematext.com/pricing](https://sematext.com/pricing) for current volumes and prices. For higher volumes or a custom plan, contact [sales@sematext.com](mailto:sales@sematext.com).

Every App also has a **daily span limit**. Once an App reaches it, Sematext rejects further spans for the rest of the day, which also caps overage. More on this [below](#step-5-cap-spending-with-the-daily-limit).

## Step 1: Find Out Where Your Spans Come From

Start with what you're paying for now:

- **App Settings → Usage** shows spans per day for the App, compared with your plan's included volume and the daily limit.
- **[Traces Explorer](/docs/tracing/reports/explorer/)**, filtered by service, shows which services and endpoints produce the most traces.

Spans per day work out roughly as:

```
spans/day ≈ requests/day × spans per trace × sampling rate
```

So there are three things to reduce: requests you trace but don't need, spans per trace, and the sampling rate. Work through them in that order. The first two cost you no visibility you care about.

## Step 2: Stop Tracing Requests Nobody Looks At

Health checks, readiness and liveness probes, metrics scrapes and static assets often make up a large share of requests. They rarely make up a useful share of traces. A Kubernetes probe hitting every pod every 10 seconds adds up to thousands of traces per pod per day.

Most OpenTelemetry HTTP instrumentations can ignore requests by path. In Node.js, for example:

```javascript
const { HttpInstrumentation } = require('@opentelemetry/instrumentation-http');

new HttpInstrumentation({
  ignoreIncomingRequestHook: (req) =>
    ['/health', '/ready', '/metrics'].includes(req.url),
});
```

Check your language's HTTP or framework instrumentation for the equivalent option. You can also do this in a custom sampler: see [Sampling](/docs/tracing/sampling/). For uptime checks on these endpoints, [Synthetic Monitoring](/docs/synthetics/) is the better tool.

## Step 3: Trim Spans per Trace

Auto-instrumentation creates spans for everything it can see. Some of them are noise: a span for every DNS lookup, every file read, or every Redis command in a tight loop. Turning off instrumentations you don't need cuts spans from **every** trace:

| Language | How to disable an instrumentation |
|----------|-----------------------------------|
| Java agent | `-Dotel.instrumentation.<name>.enabled=false` |
| Node.js | `OTEL_NODE_DISABLED_INSTRUMENTATIONS=fs,dns,net` |
| Python | `OTEL_PYTHON_DISABLED_INSTRUMENTATIONS=redis,sqlite3` |

If you create spans by hand, don't wrap tiny functions that run many times per request. Add an attribute or a span event to the parent span instead.

## Step 4: Sample at the Entry Point

Once the noise is gone, sampling reduces what's left. Configure it in the OpenTelemetry SDK of each application. The Sematext Agent forwards every span it receives and does not sample.

The recommended setting is parent-based, ratio sampling:

```bash
export OTEL_TRACES_SAMPLER=parentbased_traceidratio
export OTEL_TRACES_SAMPLER_ARG=0.1   # keep 10% of traces
```

With `parentbased_*`, only the service that **starts** a trace (usually your gateway or frontend) makes the sampling decision. Every downstream service follows it, so traces stay complete instead of having missing pieces.

This means you can't sample a downstream service like payments at 50% while the gateway in front of it samples at 1%. Payments only sees the 1% of traces the gateway kept. Set per-service rates on your **entry-point** services. That is where sampling saves money.

Reasonable starting points for production entry points:

| Traffic at the entry point | Starting rate |
|----------------------------|---------------|
| Under ~10 requests/s | 100% |
| ~10–100 requests/s | 10–50% |
| ~100–1,000 requests/s | 1–10% |
| Over ~1,000 requests/s | 0.1–1% |

Then adjust with the formula from Step 1 until your daily volume fits your plan. Development and staging usually have little traffic and can run at 100%.

### Keeping Every Error Trace

Head sampling decides when a trace **starts**, before anyone knows whether it will fail or be slow. A sampler cannot "always keep errors". At 1%, you keep about 1% of your error traces too.

If you need every error and every slow trace, use **tail sampling**:

1. Run an [OpenTelemetry Collector](https://opentelemetry.io/docs/collector/) with the `tail_sampling` processor between your applications and Sematext.
2. Send it 100% of traces.

The Collector waits for each trace to finish, then decides what to keep:

```yaml
processors:
  tail_sampling:
    decision_wait: 10s
    policies:
      - name: errors
        type: status_code
        status_code: { status_codes: [ERROR] }
      - name: slow
        type: latency
        latency: { threshold_ms: 1000 }
      - name: baseline
        type: probabilistic
        probabilistic: { sampling_percentage: 5 }
```

A trace is kept if any policy matches. This keeps every error and every slow trace, plus 5% of everything else. Tail sampling needs all spans of a trace to reach the same Collector instance. If you run more than one, put a `loadbalancing` exporter by trace ID in front of them.

### What Sampling Does to Your Charts

Sematext builds request counts, throughput and error counts from the spans it receives. It does not scale them back up by your sampling rate. At 10% sampling:

- **Request and error counts** show about 10% of the real numbers.
- **Error rates and latency percentiles** remain good estimates, because they are ratios and distributions taken from a random sample.

Keep this in mind when you set count-based [alerts](/docs/tracing/alerts/creating-alerts/), and when you compare services sampled at different rates. With tail sampling, errors are over-represented on purpose, so error *rates* will look higher than they really are.

## Step 5: Cap Spending with the Daily Limit

Even with sampling in place, a deploy that turns on debug instrumentation or a traffic spike can multiply your span volume. The **daily span limit** is a safety net. Set it in **App Settings → Usage**.

- By default it's twice your plan's included daily spans, up to the tier's maximum.
- You can lower it as far as the included daily volume, which means no overage at all. You can also raise it up to the tier maximum.
- Sematext notifies you when an App reaches 90% of its limit.
- Once the limit is reached, Sematext rejects spans for the rest of the day (HTTP 429), and you lose that data.

Set the limit high enough to absorb normal peaks, and treat the 90% notification as a signal to look for what changed. You can also [alert](/docs/tracing/alerts/creating-alerts/) on span count to catch growth earlier.

## Step 6: Match Plan and Retention to Each Environment

Retention and the daily limit belong to the **App**, not to individual services or traces. You can't keep production traces for 30 days and staging traces for 1 day in the same App. To give environments different retention, limits and plans, send each one to its own Tracing App:

- **Production**: the retention you need for investigations and comparisons, sized for your sampled volume.
- **Staging / development**: a small plan with short retention, often fine at 100% sampling.

Point each environment's exporter at a different App token. If you use the Sematext Agent, its `token-groups` setting can route services to different Apps.

## What Doesn't Change Your Bill

Since billing counts spans, some common advice doesn't apply here:

- **Large attributes don't cost more**, but they can hit [limits](/docs/tracing/tracing-limits/). Sematext drops (it does not truncate) attribute values longer than 4,096 characters and attributes beyond 64 per span. To have the SDK truncate instead, set `OTEL_ATTRIBUTE_VALUE_LENGTH_LIMIT=4096` and `OTEL_SPAN_ATTRIBUTE_COUNT_LIMIT=64`.
- **Span name cardinality doesn't cost more**, but it makes traces hard to group and search. Follow the OpenTelemetry naming conventions: `GET /api/users/{id}` (HTTP method plus route template), not `GET /api/users/12345`.

Never put secrets, passwords or personal data in span attributes or names, whatever the cost.

## Checklist

- [ ] Check spans per day in **App Settings → Usage** and find the top services in Traces Explorer
- [ ] Stop tracing health checks, probes, metrics scrapes and static assets
- [ ] Disable instrumentations that create spans you never look at
- [ ] Set `parentbased_traceidratio` sampling on entry-point services
- [ ] If you must keep every error or slow trace, add a Collector with tail sampling
- [ ] Adjust count-based alerts for your sampling rate
- [ ] Set a daily span limit that covers normal peaks
- [ ] Use separate Tracing Apps for production and non-production

## Related Documentation

- [Sampling Configuration](/docs/tracing/sampling/)
- [Trace Data Limits](/docs/tracing/tracing-limits/)
- [OpenTelemetry SDKs](/docs/tracing/sdks/)
- [Tracing Alerts](/docs/tracing/alerts/creating-alerts/)
- [Sematext Agent OpenTelemetry Configuration](/docs/agents/sematext-agent/opentelemetry/)
