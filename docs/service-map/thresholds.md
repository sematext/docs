title: Service Map Thresholds
description: Customize when Service Map services and dependencies turn orange or red

Thresholds decide when services and dependencies turn orange or red on the [Service Map](/docs/service-map/), in the [details panels](/docs/service-map/details-panels/), and on the [timeline](/docs/service-map/live-and-replay/).

## Customizing Thresholds

Default health thresholds may not fit every environment. Click the **Thresholds** button in the toolbar to customize warning and critical levels:

![Thresholds button and Edit Thresholds dialog](../images/tracing/service-map-thresholds.webp)

### Service Error Rate

Configure which error rate is considered healthy, degraded (warning), or critical. These thresholds color the nodes and the timeline bars. The defaults are below 2% for healthy and above 4% for critical.

### Latency Threshold

Configure the latency (in milliseconds) above which an edge is shown as slow. The default is 500 ms.

Changes apply immediately to the map, the details panels, and the timeline, and they're saved for the Tracing App.

The **Quick Guide** button in the top-right corner of the Service Map shows the colors with your current thresholds.

## Related Documentation

- [Service Map Overview](/docs/service-map/)
- [Live and Replay](/docs/service-map/live-and-replay/)
- [Details Panels](/docs/service-map/details-panels/)
- [Filters](/docs/service-map/filters/)
- [Traces Explorer](/docs/tracing/reports/explorer/)
