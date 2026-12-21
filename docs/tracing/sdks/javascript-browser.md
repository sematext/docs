title: Browser JavaScript OpenTelemetry SDK for Sematext Tracing
description: Instrument browser applications (React, Vue, Angular, plain JavaScript) with OpenTelemetry JS 3.x and send traces directly to Sematext Tracing

## Browser JavaScript OpenTelemetry SDK

This guide shows how to instrument a browser application with OpenTelemetry and send traces straight from the browser to Sematext Tracing. It covers React, Vue, Angular and plain JavaScript, using OpenTelemetry JS 3.x.

Browser tracing lets you:

- See how long page loads, user interactions and API calls take, as your users experience them
- Follow a request from a click in the browser through every backend service it touches
- Find the slow step in a user flow (checkout, search, sign-up)

## Before You Start

You need:

- A Sematext Tracing App ([create one here](/docs/tracing/create-tracing-app/)) and its token
- A bundler that resolves `package.json` subpath imports. OpenTelemetry JS 3.x selects its browser code through `#platform` imports. Vite works as is, as does webpack 5.54 or newer. Webpack 4 fails with a "Can't resolve '#platform'" error.
- `@opentelemetry/api` 1.10.x. Every 3.x package needs it.

You do not need an agent, a collector or a reverse proxy. The [managed OTLP endpoint](/docs/guide/managed-otlp-endpoint/) accepts cross-origin requests, so the browser sends traces to it directly:

| Region | Traces endpoint |
|--------|-----------------|
| US | `https://otlp-receiver.sematext.com/v1/traces` |
| EU | `https://otlp-receiver.eu.sematext.com/v1/traces` |

Authenticate with your Tracing App token in the `X-API-Token` header. `Authorization: Bearer <token>` works too.

!!! note "Your token is visible in the page"
    Anyone who opens the browser's developer tools can read the token. It can only write data to your App, not read it. Still, give the browser application its own Tracing App, and rotate the token if it is abused.

## Choosing a Setup

OpenTelemetry offers two ways to instrument a browser application:

- **Standard setup (recommended).** The OpenTelemetry JS tracing SDK with the web auto-instrumentations: fetch, XMLHttpRequest, document load and user interactions. Most of this page uses it.
- **OpenTelemetry Browser SDK (experimental).** `@opentelemetry/browser-sdk` is newer and is developed by the OpenTelemetry Browser group. It adds Web Vitals, navigation timing, long animation frames and error capture, and setup takes one call. It is still pre-1.0, so releases can break things. See [OpenTelemetry Browser SDK (Experimental)](#opentelemetry-browser-sdk-experimental) below.

Do not mix the two. Each patches `fetch` and XMLHttpRequest on its own, so every request would be recorded twice.

## Standard Setup

This setup was tested with `@opentelemetry/api` 1.10.0, `sdk-trace` 3.2.0, `resources` 3.2.0, `core` 3.2.0, `exporter-trace-otlp-http` 0.303.0, `instrumentation` 0.303.0 and `auto-instrumentations-web` 0.72.0.

### 1. Install the Packages

```bash
npm install @opentelemetry/api@^1.10.0 \
  @opentelemetry/sdk-trace \
  @opentelemetry/resources \
  @opentelemetry/core \
  @opentelemetry/semantic-conventions \
  @opentelemetry/exporter-trace-otlp-http \
  @opentelemetry/instrumentation \
  @opentelemetry/auto-instrumentations-web
```

!!! note "Upgrading from an older setup?"
    `@opentelemetry/sdk-trace` replaces `@opentelemetry/sdk-trace-web` and `@opentelemetry/sdk-trace-base`, which are deprecated. The 3.x API has also changed:

    - `TracerProvider` replaces `WebTracerProvider`.
    - Span processors go in the constructor (`spanProcessors: [...]`). `addSpanProcessor()` no longer exists.
    - `BatchSpanProcessor` takes an options object: `new BatchSpanProcessor({ exporter })`.
    - `resourceFromAttributes({...})` replaces `new Resource({...})`.
    - There is no `provider.register()`. Register the provider, context manager and propagator through `@opentelemetry/api`, as shown below.

### 2. Create the Tracing Setup File

```javascript
// tracing.js
import { context, propagation, trace } from '@opentelemetry/api';
import {
  CompositePropagator,
  W3CBaggagePropagator,
  W3CTraceContextPropagator,
} from '@opentelemetry/core';
import { resourceFromAttributes } from '@opentelemetry/resources';
import {
  BatchSpanProcessor,
  ParentBasedSampler,
  StackContextManager,
  TraceIdRatioBasedSampler,
  TracerProvider,
} from '@opentelemetry/sdk-trace';
import { ATTR_SERVICE_NAME, ATTR_SERVICE_VERSION } from '@opentelemetry/semantic-conventions';
import { OTLPTraceExporter } from '@opentelemetry/exporter-trace-otlp-http';
import { registerInstrumentations } from '@opentelemetry/instrumentation';
import { getWebAutoInstrumentations } from '@opentelemetry/auto-instrumentations-web';

// Pick your region. EU: https://otlp-receiver.eu.sematext.com/v1/traces
const OTLP_TRACES_URL = 'https://otlp-receiver.sematext.com/v1/traces';
const TRACING_APP_TOKEN = '<your-tracing-app-token>';

// Your own API origins. Only requests to these get trace headers (see "Connecting
// Frontend and Backend Traces"). Never use /.*/ here.
const API_ORIGINS = [/^https:\/\/api\.example\.com\//];

const tracerProvider = new TracerProvider({
  resource: resourceFromAttributes({
    [ATTR_SERVICE_NAME]: 'checkout-ui',
    [ATTR_SERVICE_VERSION]: '1.4.2',
    // Sematext reads deployment.environment, not the newer deployment.environment.name
    'deployment.environment': 'production',
  }),
  // Keep 10% of new traces. A trace that started elsewhere keeps its own decision.
  sampler: new ParentBasedSampler({ root: new TraceIdRatioBasedSampler(0.1) }),
  spanProcessors: [
    new BatchSpanProcessor({
      exporter: new OTLPTraceExporter({
        url: OTLP_TRACES_URL,
        headers: { 'X-API-Token': TRACING_APP_TOKEN },
      }),
    }),
  ],
});

trace.setGlobalTracerProvider(tracerProvider);
context.setGlobalContextManager(new StackContextManager().enable());
propagation.setGlobalPropagator(
  new CompositePropagator({
    propagators: [new W3CTraceContextPropagator(), new W3CBaggagePropagator()],
  }),
);

registerInstrumentations({
  instrumentations: [
    getWebAutoInstrumentations({
      '@opentelemetry/instrumentation-fetch': {
        propagateTraceHeaderCorsUrls: API_ORIGINS,
      },
      '@opentelemetry/instrumentation-xml-http-request': {
        propagateTraceHeaderCorsUrls: API_ORIGINS,
      },
    }),
  ],
});
```

This records:

| Instrumentation | Spans |
|-----------------|-------|
| `@opentelemetry/instrumentation-document-load` | The initial page load, plus a span for each resource it loaded |
| `@opentelemetry/instrumentation-fetch` | Each `fetch()` call |
| `@opentelemetry/instrumentation-xml-http-request` | Each XMLHttpRequest, which includes axios |
| `@opentelemetry/instrumentation-user-interaction` | Clicks, with the requests they trigger nested inside |

To turn one off, pass `{ enabled: false }` under its name, for example `'@opentelemetry/instrumentation-user-interaction': { enabled: false }`.

The service name, version and environment are hardcoded here. In a real app, inject them at build time. With Vite, for example, use `import.meta.env.VITE_APP_VERSION`.

### 3. Load It First

Import `tracing.js` before anything else in your entry point, so it patches `fetch` and XMLHttpRequest before your app or any library uses them.

=== "React"

    ```javascript
    // main.jsx
    import './tracing';
    import { StrictMode } from 'react';
    import { createRoot } from 'react-dom/client';
    import App from './App';

    createRoot(document.getElementById('root')).render(
      <StrictMode>
        <App />
      </StrictMode>,
    );
    ```

=== "Vue"

    ```javascript
    // main.js
    import './tracing';
    import { createApp } from 'vue';
    import App from './App.vue';

    createApp(App).mount('#app');
    ```

=== "Angular"

    ```typescript
    // main.ts
    import './tracing';
    import { bootstrapApplication } from '@angular/platform-browser';
    import { appConfig } from './app/app.config';
    import { AppComponent } from './app/app.component';

    bootstrapApplication(AppComponent, appConfig).catch((err) => console.error(err));
    ```

=== "Plain JavaScript"

    ```javascript
    // app.js
    import './tracing';
    // ... the rest of your app
    ```

### 4. Check That Traces Arrive

Load the app and open the Network tab in your browser's developer tools. Within about five seconds you should see a `POST` to `/v1/traces` that returns `200`. The traces show up in [Traces Explorer](/docs/tracing/reports/explorer/) shortly after.

While you test, set the sampler ratio to `1` or remove the `sampler` line. At 10%, most page loads send nothing.

## Creating Your Own Spans

Automatic instrumentation shows you requests and clicks. To see the steps in a business flow, such as "load cart" or "submit order", create your own spans.

### A Reusable Helper

Use `startActiveSpan` rather than `startSpan`. It makes the new span the current one, so a `fetch` started inside the callback becomes its child span.

```javascript
// traced.js
import { SpanStatusCode, trace } from '@opentelemetry/api';

const tracer = trace.getTracer('checkout-ui');

export function traced(name, attributes, fn) {
  return tracer.startActiveSpan(name, { attributes }, async (span) => {
    try {
      return await fn(span);
    } catch (err) {
      span.recordException(err);
      span.setStatus({ code: SpanStatusCode.ERROR, message: err.message });
      throw err;
    } finally {
      span.end();
    }
  });
}
```

Leave the status unset when the operation succeeds. Use `SpanStatusCode.ERROR` for failures, never a bare number.

!!! warning "Context is lost after `await`"
    By default, the current span is tracked only during synchronous code (`StackContextManager`). Inside `traced()`, a request made before the first `await` is linked to your span. A request made after an `await` starts a new trace. You can fix this in either of two ways:

    - Pass the span along explicitly (see `withSpan` below).
    - Use `ZoneContextManager` from `@opentelemetry/context-zone`. It tracks context across `await`, but only if your build compiles `async`/`await` down to ES2015, because zone.js cannot follow native `async`/`await`. Angular apps that still use zone.js meet this requirement already.

```javascript
// Run fn with span as the current span, even after an await.
import { context, trace } from '@opentelemetry/api';

export const withSpan = (span, fn) => context.with(trace.setSpan(context.active(), span), fn);

// Usage
await traced('checkout.submit', { 'app.cart.items': items.length }, async (span) => {
  const quote = await (await fetch('/api/quote')).json(); // child of checkout.submit
  await withSpan(span, () =>                              // also a child, despite the awaits
    fetch('/api/orders', { method: 'POST', body: JSON.stringify(quote) }),
  );
});
```

### React

```javascript
// UserDashboard.jsx
import { useEffect, useState } from 'react';
import { traced } from './traced';

export default function UserDashboard({ userId }) {
  const [user, setUser] = useState(null);

  useEffect(() => {
    traced('dashboard.load-user', { 'app.user.id': userId }, async () => {
      const response = await fetch(`/api/users/${userId}`);
      setUser(await response.json());
    }).catch(() => {});
  }, [userId]);

  return user ? <h1>Welcome, {user.name}!</h1> : <p>Loading…</p>;
}
```

### Vue

```vue
<!-- ProductCatalog.vue -->
<script setup>
import { onMounted, ref } from 'vue';
import { traced } from './traced';

const products = ref([]);

onMounted(() =>
  traced('catalog.load', { 'app.component': 'ProductCatalog' }, async () => {
    const response = await fetch('/api/products');
    products.value = await response.json();
  }),
);
</script>

<template>
  <ul>
    <li v-for="p in products" :key="p.id">{{ p.name }}</li>
  </ul>
</template>
```

### Angular

```typescript
// tracing.service.ts
import { Injectable } from '@angular/core';
import { Attributes, SpanStatusCode, trace } from '@opentelemetry/api';

@Injectable({ providedIn: 'root' })
export class TracingService {
  private tracer = trace.getTracer('checkout-ui');

  run<T>(name: string, attributes: Attributes, fn: () => Promise<T>): Promise<T> {
    return this.tracer.startActiveSpan(name, { attributes }, async (span) => {
      try {
        return await fn();
      } catch (err) {
        const error = err instanceof Error ? err : new Error(String(err));
        span.recordException(error);
        span.setStatus({ code: SpanStatusCode.ERROR, message: error.message });
        throw err;
      } finally {
        span.end();
      }
    });
  }
}
```

### Attributes

- Use the standard [OpenTelemetry attribute names](https://opentelemetry.io/docs/specs/semconv/) where one exists: `http.response.status_code` (not `http.status_code`), `url.full` (not `http.url`), and `deployment.environment` (the one exception: Sematext does not read the newer `deployment.environment.name` yet). The instrumentations already set the HTTP ones for you.
- Prefix your own attributes with your app or company name (`app.user.id`, `app.cart.items`) so they cannot clash with future standard names.
- Never put passwords, tokens, session IDs or personal data in span names or attributes. Anyone who can read your traces will see them.
- Keep span names low-cardinality: `dashboard.load-user`, not `load user 4711`. Put the ID in an attribute.

## Connecting Frontend and Backend Traces

Fetch and XMLHttpRequest instrumentation add a `traceparent` header to outgoing requests, so the backend span joins the browser's trace. Your backend must run OpenTelemetry too, for example with the [Node.js SDK](/docs/tracing/sdks/nodejs/).

- **Same-origin requests** (`/api/...` on the page's own host) always get the header.
- **Cross-origin requests** get it only when the URL matches `propagateTraceHeaderCorsUrls`. List only your own APIs. A browser sends `traceparent` to another origin only after a CORS preflight, so a third-party API that doesn't allow the header will fail.
- **Your API must allow the headers in CORS.** Add `traceparent` and `tracestate` (and `baggage`, if you use it) to `Access-Control-Allow-Headers` on every API origin you listed. If you skip this, the browser blocks the request and your app breaks, not just the trace.

## Sampling and Overhead

- `ParentBasedSampler` with `TraceIdRatioBasedSampler(0.1)` keeps one trace in ten. Lower the ratio for high-traffic sites. See [Sampling](/docs/tracing/sampling/).
- `BatchSpanProcessor` sends spans every five seconds, at most 512 per request. It also flushes when the page is hidden, for example when the user switches tabs or closes the page. The defaults suit most apps. To tune them, pass `maxExportBatchSize`, `maxQueueSize`, `scheduledDelayMillis` and `exportTimeoutMillis` next to `exporter`.
- Turn off the instrumentations you don't need. `instrumentation-user-interaction` produces the most spans.

## OpenTelemetry Browser SDK (Experimental)

`@opentelemetry/browser-sdk` and `@opentelemetry/browser-instrumentation` replace the setup above with one call. They are pre-1.0 (tested with `browser-sdk` 0.11.0 and `browser-instrumentation` 0.15.0), so releases can break things. Pin the exact versions you use.

```bash
npm install @opentelemetry/browser-sdk @opentelemetry/browser-instrumentation @opentelemetry/api@^1.10.0
```

```javascript
// tracing.js
import { startBrowserSdk } from '@opentelemetry/browser-sdk';
import { DocumentLoadInstrumentation } from '@opentelemetry/browser-instrumentation/experimental/document-load';
import { FetchInstrumentation } from '@opentelemetry/browser-instrumentation/experimental/fetch';
import { XhrInstrumentation } from '@opentelemetry/browser-instrumentation/experimental/xhr';

const API_ORIGINS = [/^https:\/\/api\.example\.com\//];

startBrowserSdk({
  serviceName: 'checkout-ui',
  serviceVersion: '1.4.2',
  resourceAttributes: { 'deployment.environment': 'production' },
  traces: {
    exportConfig: {
      url: 'https://otlp-receiver.sematext.com/v1/traces', // EU: https://otlp-receiver.eu.sematext.com/v1/traces
      headers: { 'X-API-Token': '<your-tracing-app-token>' },
    },
  },
  instrumentations: [
    new DocumentLoadInstrumentation(),
    new FetchInstrumentation({ propagateTraceHeaderCorsUrls: API_ORIGINS }),
    new XhrInstrumentation({ propagateTraceHeaderCorsUrls: API_ORIGINS }),
  ],
});
```

The `traced()` helper and the framework examples above work unchanged with this setup. The same `await` caveat applies.

The Browser SDK's other instrumentations (Web Vitals, navigation, user actions, errors, console, long animation frames) send OpenTelemetry **logs**, not spans. To collect them, add a `logs` section next to `traces`. Point it at `/v1/logs`, with the token of a [Logs App](/docs/logs/) in its own `exportConfig.headers`, not your Tracing App token.

## Troubleshooting

No `POST /v1/traces` in the Network tab:

- Make sure `tracing.js` is imported first and runs.
- Set the sampler ratio to `1` while testing.
- Spans are sent only after they end. Make sure every span you start reaches `span.end()`.

`POST /v1/traces` fails:

- **401 or 403**: the token is wrong, or it belongs to an App in the other region. US tokens work only with the US endpoint, EU tokens only with the EU endpoint.
- **CORS error on the `OPTIONS` request**: check the URL. The receiver allows any origin for `POST` to `/v1/traces`.

Your own API calls start failing with CORS errors after adding tracing: your API doesn't allow the `traceparent` header. Allow it, or remove that origin from `propagateTraceHeaderCorsUrls`. See [Connecting Frontend and Backend Traces](#connecting-frontend-and-backend-traces).

The build fails with `Can't resolve '#platform'`: your bundler doesn't support subpath imports. Upgrade to webpack 5.54 or newer, or use Vite.

The build fails because `@opentelemetry/api` lacks an export: install `@opentelemetry/api@^1.10.0`.

Browser spans and backend spans are separate traces: see [Connecting Frontend and Backend Traces](#connecting-frontend-and-backend-traces). If only requests made after an `await` are unlinked, see the warning under [A Reusable Helper](#a-reusable-helper).

To see what the SDK is doing, turn on its debug log while you develop:

```javascript
import { diag, DiagConsoleLogger, DiagLogLevel } from '@opentelemetry/api';

diag.setLogger(new DiagConsoleLogger(), DiagLogLevel.DEBUG);
```

## Next Steps

- [View your traces in Traces Explorer](/docs/tracing/reports/explorer/)
- [Set up alerts for frontend performance](/docs/tracing/alerts/creating-alerts/)
- [Configure sampling strategies](/docs/tracing/sampling/)
- [Instrument your backend with the Node.js SDK](/docs/tracing/sdks/nodejs/)

## Related Documentation

- [Getting Started with Tracing](/docs/tracing/getting-started/)
- [Managed OTLP Endpoint](/docs/guide/managed-otlp-endpoint/): the direct-to-Sematext endpoint, US and EU
- [Sematext Agent OpenTelemetry Configuration](/docs/agents/sematext-agent/opentelemetry/)
- [Troubleshooting Guide](/docs/tracing/troubleshooting/)
