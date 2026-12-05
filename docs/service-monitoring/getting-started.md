title: Getting Started with Service Monitoring
description: Prepare your hosts and verify network topology and API traffic in Service Monitoring

Service Monitoring uses an [Infra App](/docs/monitoring/infrastructure/) and [Sematext Agent](/docs/agents/sematext-agent/installation/) on the hosts you want to observe. For Kubernetes, deploy the agent on the worker nodes whose workloads you want to monitor.

## Requirements

| Feature | Minimum Sematext Agent version |
|---|---|
| Network Map | 4.5.2 |
| Services, API Radar | 4.5.3 |

See the [Network Map setup guide](../network-map/getting-started.md) for network collection requirements and enabling topology collection. API Radar shows an outdated-agent banner when monitored hosts need an agent update. Use [Go to Fleet](/docs/fleet/fleet/) to identify those hosts.

<!-- Release check: confirm API Radar activation, supported platforms/kernels/protocols, TLS library coverage, and whether API collection needs a separate setting. -->

## Verify services

Open **Service Monitoring → Services → All Services**. Check that the services you expect appear with request rates. Turn on **Show idle services** to include services without traffic in the selected time range. Open a service and check its **Instances** tab for the pods or processes behind it.

## Verify network data

Open **Service Monitoring → Network → Map**. Check that services and their connections appear. Switch to **Kubernetes**, **Hosts**, or **Connections** to inspect the same topology in tables.

If data is missing, see [Network Map Troubleshooting](../network-map/troubleshooting.md).

## Verify API data

1. Open **Service Monitoring → API Radar → Overview**.
2. Select a time range containing traffic to the service you want to inspect.
3. Open **Endpoints** and find a method and path for that service.
4. Select the endpoint and inspect its request volume, observation status, and available metrics.

## Link services to traces and deploys

- Set each service's OpenTelemetry `service.name` (`OTEL_SERVICE_NAME`) to the name shown in Services. See [Use a Consistent service.name](/docs/events/correlation/#use-a-consistent-servicename).
- Send a [deployment event](/docs/events/adding/#example-2) with `service.name` from your CI/CD pipeline for each deploy.

## Next steps

- Browse [Services](services/index.md) and open a [service page](services/service-page.md).
- Explore the [Network Map](../network-map/index.md) to understand service dependencies and infrastructure connections.
- Use [Network tables](../network-map/tabular-views.md) to inspect Kubernetes workloads, hosts, and connections.
- Review the [API Radar Overview](api-radar/services-overview.md) to find services and endpoints requiring attention.
- Investigate request volume, latency, and errors in [Endpoints](api-radar/endpoints.md).
- Manage [Ignored Endpoints](api-radar/ignored-endpoints.md) and review [SSL Certificates](api-radar/ssl-certificates.md).
