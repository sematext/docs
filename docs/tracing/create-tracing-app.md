title: Creating a Tracing App
description: Step-by-step guide to the Tracing App creation wizard in Sematext Cloud, for both the managed OTLP endpoint and the Sematext Agent

This guide walks through each step of the Tracing App creation wizard in Sematext Cloud, from naming the App to instrumenting your application. For a shorter path, see the [quick start](/docs/tracing/#quick-start).

!!! info "Choosing how your app sends telemetry"
    The wizard's **Send Traces to Sematext** step offers two flows: the [**managed OTLP endpoint**](/docs/guide/managed-otlp-endpoint/) (ship directly, simplest setup) or the [**Sematext Agent**](/docs/agents/sematext-agent/opentelemetry/) (routes through a local agent and adds eBPF metrics, Network Map, infrastructure monitoring). See [Choose How to Send Traces](/docs/tracing/#choose-how-to-send-traces) for a comparison. You can also mix flows across services.

!!! tip "Using an AI coding agent?"
    Load the [sematext-otel skill](/docs/guide/ai-powered-otel-onboarding/) into [Claude Code](https://docs.claude.com/en/docs/claude-code) (or any agent that can read a markdown URL) and it will walk you through the instrumentation conversationally, picking the right SDK, endpoint, protocol and headers, and produce the env-var block ready to paste.

**What is a Tracing App?** In Sematext, an [App](/docs/guide/app-guide/) is a container for your data. A Tracing App collects and stores distributed traces from your applications, providing a dedicated space to analyze performance, errors and dependencies. Each App is isolated and has its own access controls, plan and alert configuration.

## Prerequisites

- A Sematext Cloud account ([sign up free](https://apps.sematext.com/ui/registration))
- Access to your application's deployment configuration (auto-instrumentation needs no code changes) or source code (for manual instrumentation)
- Only for the Sematext Agent flow: the ability to install the [Sematext Agent](/docs/agents/sematext-agent/installation/) on your hosts or cluster

## Wizard Steps

### Step 1: Name Your App

1. Log in to [Sematext Cloud](https://apps.sematext.com).
2. Click "Create App" and select "Tracing" as the App type.
3. Enter a descriptive name for your Tracing App, e.g. "production-api", "user-service" or "payment-gateway".

![Name Your App](/docs/images/tracing/tracing-new-app-step1-name.png)

### Step 2: Select the Plan

Choose the plan for this App. See features, retention and pricing at [sematext.com/pricing](https://sematext.com/pricing).

### Step 3: Select Infra App

Every Tracing App is linked to an Infra App:

- Select an existing Infra App, or
- Create a new one (click "+ New Infra App"). If you have no Infra App, the wizard creates one for you.

The Sematext Agent reports to the Infra App, which gives you host and container monitoring next to your traces. With the managed OTLP endpoint, you do not need to install anything for it.

![Plan and Infra App Selection](/docs/images/tracing/tracing-new-app-step2-plan-infra.png)

Click **Create App**. The Tracing App is created and the wizard continues.

### Step 4: Send Traces to Sematext

Choose how your application exports traces.

**OTLP Endpoint (Recommended)**

The wizard shows the OTLP configuration with your Tracing App token already filled in. Pick OTLP/HTTP (recommended) or OTLP/gRPC and copy the env vars into your application's environment. No agent is needed: continue to Step 5.

![Managed OTLP endpoint option in the App creation wizard](/docs/images/guide/new-otel-app-managed-otlp.png)

The endpoints, regions and authentication headers are described in [Managed OTLP Endpoint](/docs/guide/managed-otlp-endpoint/).

**Sematext Agent as OTLP receiver**

Your application sends traces to a local Sematext Agent, which forwards them to Sematext.

![Agent Installation](/docs/images/tracing/tracing-new-app-step3-agent-install.png)

- **Configure Existing Agents**: if the Sematext Agent already runs on your infrastructure, the wizard shows the commands that enable its traces receiver.
- **Install New Agent**: choose a deployment method and follow the commands shown in the UI:

| Method | Best for | Options |
|---|---|---|
| Single Host | Development, single servers, testing | Linux, Windows (command line or GUI installer) |
| Server Fleet | Many servers managed centrally | Ansible, Windows Group Policy |
| Containerized | Docker and container platforms | Docker, Swarm, Nomad, AWS ECS |
| Kubernetes | Kubernetes clusters (AKS, EKS, GKE, OpenShift, Rancher) | Helm, kubectl, Sematext Operator; runs as a DaemonSet |

![Containerized Installation](/docs/images/tracing/tracing-new-app-step3-containerized.png)

Once the agent is running and communicating, the wizard shows "Host Detected".

![Host Detected](/docs/images/tracing/tracing-new-app-step3-host-detected.png)

### Step 5: Instrument Your Application

The last step points you to the **[Sematext OpenTelemetry Examples Repository](https://github.com/sematext/sematext-otel-onboarding)**, which has working examples for bare metal, Docker and Kubernetes, with auto-instrumentation (no code changes, recommended for getting started) and manual instrumentation. For languages without an example there, the wizard links to the [SDK guides](/docs/tracing/sdks/#supported-languages).

![Instrument Your Application](/docs/images/tracing/tracing-new-app-step4-instrument.png)

**Your tokens:** the wizard displays:

- **Tracing Token**: the Tracing App token. With the managed OTLP endpoint, it goes in your application's exporter configuration (`OTEL_EXPORTER_OTLP_TRACES_HEADERS=X-API-TOKEN=<tracing-app-token>`).
- **Infra Token**: the Infra App token, used by the Sematext Agent.

With the Sematext Agent flow, neither token goes in your application's configuration: the agent holds the tokens and routes traces by `service.name`.

![Tokens and Endpoints](/docs/images/tracing/tracing-new-app-step4-endpoints.png)

**Agent Endpoints Reference (Advanced):** with the Sematext Agent flow, your application sends traces to the agent on these OTLP endpoints:

| Environment | Traces (HTTP) | Traces (gRPC) |
|-------------|---------------|---------------|
| **Bare metal / Docker** | `http://localhost:4338` | `http://localhost:4337` |
| **Kubernetes** | `http://st-agent-sematext-agent.sematext.svc.cluster.local:4338` | `http://st-agent-sematext-agent.sematext.svc.cluster.local:4337` |

The agent receives metrics on ports 4318 (HTTP) and 4317 (gRPC), and logs on 4328 (HTTP) and 4327 (gRPC). See [Configure the Exporter](/docs/tracing/sdks/#configure-the-exporter).

## Quick Start Examples

Set the exporter environment variables for your flow, then start the application with your language's auto-instrumentation.

**Managed OTLP endpoint:**

```bash
export OTEL_SERVICE_NAME=your-service-name
# US region; for EU use https://otlp-receiver.eu.sematext.com
export OTEL_EXPORTER_OTLP_ENDPOINT=https://otlp-receiver.sematext.com
export OTEL_EXPORTER_OTLP_PROTOCOL=http/protobuf
export OTEL_EXPORTER_OTLP_TRACES_HEADERS=X-API-TOKEN=<tracing-app-token>
export OTEL_METRICS_EXPORTER=none
export OTEL_LOGS_EXPORTER=none
```

**Sematext Agent:**

```bash
export OTEL_SERVICE_NAME=your-service-name
export OTEL_EXPORTER_OTLP_PROTOCOL=http/protobuf
export OTEL_EXPORTER_OTLP_TRACES_ENDPOINT=http://localhost:4338/v1/traces
export OTEL_METRICS_EXPORTER=none
export OTEL_LOGS_EXPORTER=none
```

Then run the application:

=== "Java"

    ```bash
    curl -L -O https://github.com/open-telemetry/opentelemetry-java-instrumentation/releases/latest/download/opentelemetry-javaagent.jar
    java -javaagent:opentelemetry-javaagent.jar -jar your-application.jar
    ```

=== "Python"

    ```bash
    pip install "opentelemetry-distro[otlp]"
    opentelemetry-bootstrap -a install
    opentelemetry-instrument python your_app.py
    ```

=== "Node.js"

    ```bash
    npm install @opentelemetry/api @opentelemetry/auto-instrumentations-node
    node --require @opentelemetry/auto-instrumentations-node/register your-app.js
    ```

For other languages, and for sending metrics and logs as well, see the [SDK guide for your language](/docs/tracing/sdks/#supported-languages).

## What You'll Have After Completion

- A Tracing App, with its **Tracing Token**, linked to an Infra App
- [Tracing Overview](/docs/tracing/reports/overview/): key metrics and service health
- [Traces Explorer](/docs/tracing/reports/explorer/): search and filter traces
- [Trace Details](/docs/tracing/reports/trace-details/): span waterfall and span inspection
- [Service Map](/docs/service-map/): which services call each other
- [Alerts](/docs/tracing/alerts/creating-alerts/): ready to set up

## Best Practices

### Naming Conventions

- **Apps**: use environment prefixes (`prod-api`, `staging-web`)
- **Services**: use descriptive names (`user-authentication`, `payment-processor`) and follow the [service.name rules](/docs/tracing/sdks/#servicename-the-key-to-everything)
- Avoid spaces: use hyphens or underscores instead (`my-service`, not `my service`)

### Planning Your Setup

- **One App per business domain**: group related microservices that communicate with each other (e.g., all e-commerce services, all analytics services)
- **Environment separation**: different Apps for prod, staging and dev
- **Cross-service visibility**: keep communicating services in the same App to see end-to-end traces

## Troubleshooting

### No Traces Appearing

- Check that `OTEL_SERVICE_NAME` is set and the exporter variables are in the environment of the running process
- Check that auto-instrumentation is loaded (the `-javaagent` flag, `opentelemetry-instrument`, or `--require ...register`)
- See the [Troubleshooting Guide](/docs/tracing/troubleshooting/)

### Managed OTLP Endpoint

- `401`: the `X-API-TOKEN` header did not reach the receiver; check `OTEL_EXPORTER_OTLP_TRACES_HEADERS`
- `400` with `receiver rejected the payload`: the token belongs to the other region or to another App type
- See [Managed OTLP Endpoint troubleshooting](/docs/guide/managed-otlp-endpoint/#troubleshooting)

### Sematext Agent

- Check that the wizard shows "Host Detected" and the Infra App token is correct
- Check network connectivity between the application and the agent, and that ports 4337/4338 are reachable
- Review the [agent logs](/docs/agents/sematext-agent/agent-troubleshooting/) for configuration errors

## Next Steps

1. **Explore traces** in the [Traces Explorer](/docs/tracing/reports/explorer/)
2. **Set up alerts** with [tracing alerts](/docs/tracing/alerts/creating-alerts/)
3. **Add custom instrumentation**: see [manual instrumentation in the SDK guides](/docs/tracing/sdks/)
4. **Control volume and cost** with [sampling](/docs/tracing/sampling/) and [cost optimization](/docs/tracing/cost-optimization/)

## Need Help?

- Contact [support@sematext.com](mailto:support@sematext.com)
- Use live chat in Sematext Cloud
