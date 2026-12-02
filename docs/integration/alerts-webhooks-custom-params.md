title: Custom Webhooks Parameters
description: Sematext threshold, anomaly and / or heartbeat Alerts integration with generic Webhooks.

Sematext supports sending notifications to a custom Webhook.  When configuring the Webhook a number of variables can be used to customize the information sent from Sematext to the destination of your choice. 

The following variables are supported:

 * **$webHookName** - the name of the webhook
 * **$applicationId** - App identifier
 * **$applicationToken** - App token **IMPORTANT**: Anyone with access to your App token can access data in your App. Use $applicationToken only if you are sure there is no risk of the token getting compromised.
 * **$alertRuleId** - the ID for the Alert Rule
 * **$ruleType** - the type of the Alert Rule
 * **$createTimestamp** - alert creation timestamp in UTC
 * **$backToNormal** - **true** when the notification is for the incident going back to non-alerting state; **false** otherwise
 * **$title** - alert title, currently equal to ***Sematext***
 * **$description** - alert description
 * **$url** - the alert event link
 * **$troubleshootUrl** - the URL that leads to App that the alert rule belongs to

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
* API_RADAR for Service Monitoring baseline threshold alerts
* AIAW_VALUE for AI Agent Watch threshold alerts
* AIAW_BASELINE_VALUE for AI Agent Watch baseline threshold alerts
* AI_AGENT_WATCH for AI Agent Watch ???? alerts

You can use any of the above variables in the parameters when you create your custom Webhook:

<img class="content-modal-image" alt="Custom Webhook With Parameters" src="/docs/images/integrations/custom-webhook-with-parameters.png" title="Create Custom Webhook With Parameters">

If the alert definition includes a Group by tag, the tag values that triggered the alert are included automatically within the webhook payload. 

For example, if you create a Heartbeat alert, grouped by `os.host`

<img class="content-modal-image" alt="Heartbeat Groupby" src="/docs/images/integrations/heartbeat-alert-groupby.png" title="Heartbeat Groupby">

The webhook payload will have the `os.host` info that triggered the alert within the filters field.

<img class="content-modal-image" alt="Heartbeat Oshost" src="/docs/images/integrations/heartbeat-alert-oshost.png" title="Heartbeat Oshost">
