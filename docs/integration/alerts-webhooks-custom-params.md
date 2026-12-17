title: Custom Webhooks Parameters
description: Sematext threshold, anomaly and / or heartbeat Alerts integration with generic Webhooks.

Sematext supports sending notifications to a custom Webhook.  When configuring the Webhook a number of variables can be used to customize the information sent from Sematext to the destination of your choice. 

The following variables are supported:

 * **$webHookName** - the name of the webhook
 * **$applicationId** - App identifier
 * **$applicationToken** - App token **IMPORTANT**: Anyone with access to your App token can access data in your App. Use $applicationToken only if you are sure there is no risk of the token getting compromised.
 * **$appName** - the name of the App the alert rule belongs to
 * **$alertRuleId** - the ID of the Alert Rule. It is the same in the alert notification and in its back-to-normal notification
 * **$dedupKey** - a key that is the same in the alert notification, in its repeated notifications and in its back-to-normal notification. Each Group by value of an Alert Rule has its own key. See [Matching a back-to-normal notification to its alert](#matching-a-back-to-normal-notification-to-its-alert)
 * **$ruleType** - the type of the Alert Rule
 * **$title** - the name of the Alert Rule
 * **$priority** - the priority of the Alert Rule: `INFO`, `WARN`, `ERROR` or `CRITICAL`
 * **$color** - a hex color for the notification: `#33B650` for back to normal, otherwise `#00628E` for `INFO`, `#FFAF38` for `WARN` and `#DE2C00` for `ERROR` and `CRITICAL`
 * **$createTimestamp** - the time of the alert event, in seconds since the Unix epoch (UTC)
 * **$backToNormal** - **true** when the notification is for the incident going back to non-alerting state; **false** otherwise
 * **$description** - alert description
 * **$eventMessage** - the alert event's message, truncated to 350 characters
 * **$params** - the Group by tag values that triggered the alert, as a JSON-like object with single quotes, for example `{'os.host':'web-1'}`. It is `{}` when the alert rule has no Group by
 * **$url** - the link to this alert event. Each notification links to its own event, so the alert notification and its back-to-normal notification have different values
 * **$troubleshootUrl** - currently the same link as **$url**

The $ruleType values are:

* HEARTBEAT for heartbeat alerts
* AF_VALUE for Monitoring threshold alerts
* AF_ANOMALY_VALUE for Monitoring anomaly alerts
* LOGSENE_VALUE for Logs threshold alerts
* LOGSENE_ANOMALY_VALUE for Logs anomaly alerts
* RUM_VALUE for Experience threshold alerts
* RUM_ANOMALY_VALUE for Experience anomaly alerts
* SYNTHETICS_RESULT_VALUE for Synthetic monitors
* TRACES_VALUE for Tracing threshold alerts
* TRACES_ANOMALY_VALUE for Tracing anomaly alerts
* API_RADAR for Service Monitoring threshold alerts
* API_RADAR_BASELINE for Service Monitoring baseline threshold alerts
* AIAW_VALUE for AI Agent Watch threshold alerts
* AIAW_BASELINE_VALUE for AI Agent Watch baseline threshold alerts

You can use any of the above variables in the parameters when you create your custom Webhook:

<img class="content-modal-image" alt="Custom Webhook With Parameters" src="/docs/images/integrations/custom-webhook-with-parameters.png" title="Create Custom Webhook With Parameters">

### Group by tags

If the alert definition includes a Group by tag, use **$params** to send the tag values that triggered the alert.

For example, if you create a Heartbeat alert, grouped by `os.host`

<img class="content-modal-image" alt="Heartbeat Groupby" src="/docs/images/integrations/heartbeat-alert-groupby.png" title="Heartbeat Groupby">

a parameter with the value `$params` is sent as `{'os.host':'web-1'}`, where `web-1` is the host that stopped sending heartbeats.

The webhook payload also has the same values in the `filters` field, without adding a parameter for it. There they are written as `{os.host=web-1}`, and as `{}` when the alert rule has no Group by.

### Matching a back-to-normal notification to its alert

Sematext does not send a separate ID for each alert occurrence. To recognize that a back-to-normal notification belongs to an earlier alert, for example to update one ticket per alert instead of opening a new one each time, use the `dedupKey` field of the webhook payload. It is sent without adding a parameter for it, and **$dedupKey** puts the same value into a parameter of your own. The key is the same in the alert notification, in its repeated notifications and in its back-to-normal notification, and each Group by value of an alert rule has its own key, for example `12345-678-353964d51e245e64`. Treat it as an opaque string:

 * When **$backToNormal** is **false**, look for an open ticket with that key. If there is none, create one and store the key on it.
 * When **$backToNormal** is **true**, find the open ticket with that key and update or close it.

The same alert rule firing again after it went back to normal sends the same key, so match only open tickets. Do not use **$url** as the key, because it is different in each notification.

Not every alert is followed by a back-to-normal notification, so do not rely on it alone to close tickets:

 * It is sent only when **Back To Normal** notifications are turned on in the alert rule.
 * It is not sent, and not sent later either, when the alert goes back to normal while notifications are turned off in the alert rule or outside the alert rule's schedule.
 * Synthetics SSL certificate expiry and certificate change alerts are single notifications with no back-to-normal.
 * It may not be sent when the Group by value that alerted stops sending data, or when the alert rule is disabled or deleted while it is alerting.
