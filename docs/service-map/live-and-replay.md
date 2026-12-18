title: Service Map Live and Replay
description: Follow the Service Map live, or replay any past hour minute by minute at 1x, 10x, or 60x

Service Map always shows **one minute** of traffic. The timeline above the map picks which minute: the latest one (**Live**), or any minute in the past that your Tracing App's data retention covers (**Replay**).

<video style="display:block; width:100%; height:auto;" controls preload="metadata" aria-label="Using the Service Map timeline: filtering to one service, the day picker, the day strip, replay at 1x, 10x, and 60x, pausing, Live, and collapsing the timeline">
  <source src="/docs/images/tracing/service-map-replay.mp4" type="video/mp4" />
  <a href="/docs/images/tracing/service-map-replay.mp4">Watch the Service Map timeline in use</a>.
</video>

The video filters the map to one service so the bars show its error rate, then expands the timeline, hovers over a bar, moves to the previous day and back, drags the day strip to another hour, replays at 1×, 10×, and 60×, pauses, switches to Live, and collapses the timeline.

## The Timeline

![Service Map timeline, expanded](../images/tracing/service-map-timeline.webp)

Collapsed, the timeline is a single row: the start time of the minute the map shows, a strip with one bar per minute of the hour, the **Replay** button, the **Live** button, and a button to expand the timeline.

Expanded, it adds:

- **Day picker**: Previous day and next day buttons around a date picker, to jump to any day
- **Day strip**: The whole day, with a band marking the hour the hour strip shows. Drag the band to move to another hour
- **Hour strip**: One bar per minute of the hour, with a window marking the minute the map shows. Drag the window, or click a bar, to show another minute
- **Time marks**: Every 10 minutes under the hour strip
- **Playback speed**: 1×, 10×, or 60×

Each bar's **height** is the number of spans in that slice of time, and its **color** is their error rate: blue with no errors, purple at your healthy error threshold, and red at or above your [critical error threshold](/docs/service-map/thresholds/#service-error-rate). With every service counted, the bars show the error rate of all of them together, so a few failing services can turn the whole strip red: [filter](/docs/service-map/filters/) to the services you care about, or click a service to [focus](#focus-a-service) it, to see their own errors. Hover over a bar to see its time range, span count, and error rate. The hatched part of a strip is time that hasn't happened yet.

Because the map follows only where the window rests, you can drag across the whole day without the map loading every minute along the way.

## Live

Service Map opens in **Live**: it shows the latest complete minute and moves on as time goes by. The green dot on the **Live** button tells you it's on. While Live, the map refreshes every 30 seconds, so spans that arrive late still make it onto the map.

Click **Live** to switch it off and stay on the current minute. Moving the window, picking a day, or clicking **Replay** also switches Live off. Click **Live** again to jump back to the latest minute.

## Replay

Click **Replay** (the play button) to play the map forward minute by minute from the window's position, at the chosen speed:

| Speed | One hour plays in |
|-------|-------------------|
| 1× | 1 hour (real time) |
| 10× | 6 minutes |
| 60× | 1 minute |

As playback moves through the hour, nodes change color, edges appear and disappear, and request rates, latencies, and error rates update for each minute. If a minute's map is still loading, playback waits for it, the way a video waits while it buffers. Click the button again to pause, or move the window to stop playback at a minute you want to look at.

Replay stops at the end of the day's data (or at the latest minute, if you're replaying today). Click **Replay** again at the end to replay the hour on the strip.

## Services Stay in Place

Every service and dependency seen anywhere in the hour stays on the map for every minute of that hour. A service with no traffic in the current minute is shown dimmed, with no numbers, and its connections are hidden. This keeps the layout still while you scrub or replay, so you can watch traffic move instead of watching boxes jump around.

## Focus a Service

Click a service to focus on it: the map dims everything except that service and the services it calls or is called by, and the timeline strips count only the focused services. This shows you how one service's traffic and errors changed across the hour or day, so you can spot when a problem began.

![Focused service with the timeline counting only its spans](../images/tracing/service-map-focus.webp)

Clicking an edge focuses its two services the same way. Click an empty part of the map to let the focus go.

## Filters and the Timeline

The **Service Name**, **os.host**, and **Resource Attributes** [filters](/docs/service-map/filters/) also narrow what the strips count. The **Health Status**, **Performance Metrics**, and **Topology** filters judge a single minute's numbers, so they don't affect the strips. When one of them is active, an info icon next to the time says so.

## Sharing a Point in Time

The minute the map shows is part of the page URL. Copy the URL to share exactly what you're looking at with a teammate, or link to it from an incident report.

## Related Documentation

- [Service Map Overview](/docs/service-map/)
- [Live and Replay](/docs/service-map/live-and-replay/)
- [Details Panels](/docs/service-map/details-panels/)
- [Filters](/docs/service-map/filters/)
- [Thresholds](/docs/service-map/thresholds/)
- [Traces Explorer](/docs/tracing/reports/explorer/)
