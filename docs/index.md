title: Welcome to Sematext Docs
description: "Private on-premises and cloud SaaS infrastructure & application performance monitoring, log management & hosted ELK stack, Docker metrics and logs, events and alerts, and much more..."

# Welcome to Sematext

A full-stack observability tool where you can combine metrics and logs, with custom alerts, in any way you want! Have everything in one place.

_If you're new here, read below for a high-level overview of Sematext._

<div class="grid cards" markdown>

-   :sematext-logs:{ .lg .middle .logs-icon } __Logs__

    ---

    Hassle-free log monitoring & analysis
    
    [:octicons-arrow-right-24: Learn more](/docs/logs)
    
-   :sematext-infra:{ .lg .middle .new-icon } __Infra Monitoring__

    ---

    Map and monitor your whole infrastructure in real-time
    
    [:octicons-arrow-right-24: Learn more](/docs/monitoring/infrastructure/)

-   :sematext-monitoring:{ .lg .middle .monitoring-icon } __Monitoring Integrations__

    ---

    Collect service-specific metrics with prebuilt dashboards and alerts
    
    [:octicons-arrow-right-24: Learn more](/docs/monitoring/service-monitoring/)

-   :sematext-network-map:{ .lg .middle .network-map-icon } __Service Monitoring__

    ---

    Discover services and APIs without code instrumentation with Network Map and API Radar

    [:octicons-arrow-right-24: Learn more](/docs/service-monitoring/)

-   :sematext-traces:{ .lg .middle .tracing-icon } __Tracing__

    ---

    Distributed tracing with OpenTelemetry for microservices

    [:octicons-arrow-right-24: Learn more](/docs/tracing)

-   :sematext-experience:{ .lg .middle .experience-icon } __Experience__

    ---

    Frontend performance and user experience monitoring
    
    [:octicons-arrow-right-24: Learn more](/docs/experience)

-   :sematext-synthetics:{ .lg .middle .synthetics-icon } __Synthetics__

    ---
    
    Monitor APIs, websites and user journeys
    
    [:octicons-arrow-right-24: Learn more](/docs/synthetics)

-   :sematext-alerts:{ .lg .middle .alerts-icon } __Alerts__

    ---
    
    Get notified via Slack, PagerDuty, WebHooks, email, etc.
    
    [:octicons-arrow-right-24: Learn more](/docs/alerts)

-   :sematext-events:{ .lg .middle .events-icon } __Events__

    ---
    
    Capture builds, deployments, restarts, failures & other events
    
    [:octicons-arrow-right-24: Learn more](/docs/events)

-   :sematext-dashboards:{ .lg .middle .dashboards-icon } __Dashboards__

    ---
    
    Add new reports or customize pre-built dashboards
    
    [:octicons-arrow-right-24: Learn more](/docs/dashboards)

-   :sematext-tag:{ .lg .middle .tags-icon } __Tags__

    ---
    
    Better filtering and grouping in dynamic infrastructures
    
    [:octicons-arrow-right-24: Learn more](/docs/tags)

-   :sematext-team:{ .lg .middle .team-icon } __Team__

    ---
    
    App vs. Account access, team account, inviting others, setting roles
    
    [:octicons-arrow-right-24: Learn more](/docs/team)

-   :sematext-agents:{ .lg .middle .fleet-icon } __Fleet & Discovery__

    ---

    Agent fleet, discovery & automatic setup of services and logs

    [:octicons-arrow-right-24: Learn more](/docs/fleet)

-   :sematext-sparkles:{ .lg .middle .aiam-icon } __AI Agent Watch__

    ---

    Detect and alert on risky AI agent activity across your infrastructure

    [:octicons-arrow-right-24: Learn more](/docs/ai-agent-watch)

-   :sematext-mcp:{ .lg .middle .mcp-icon } __MCP Server__

    ---

    Let your AI agent query Sematext Cloud logs, metrics, traces and alerts

    [:octicons-arrow-right-24: Learn more](/docs/mcp)

</div>

## Latest Updates

Stay informed about the most recent developments in our product and agent releases.

<div class="grid cards" markdown>

-   :fontawesome-solid-newspaper:{ .lg .middle .whatsnew-icon } __What's New?__

    ---
    
    Check the latest product updates
    
    [:octicons-arrow-right-24: Learn more](https://sematext.com/product-updates/)

-   :fontawesome-solid-code-branch:{ .lg .middle .releases-icon } __Agent Releases__

    ---
    
    Learn about the latest Sematext Agent features
    
    [:octicons-arrow-right-24: Learn more](/docs/agents/sematext-agent/releasenotes)

</div>

## How Sematext works

Sematext integrations let you collect metrics, logs and events across your whole stack from frontend to backend. Our solution goes beyond collecting metrics and detects anomalies, uncovers your slowest transactions, communication between servers and applications, etc.

We expose [Sematext API](docs/logs/index-events-via-elasticsearch-api) that works with all standard log shippers and agents you're already used to, such as syslog, Logstash, Fluentd, Filebeat, Vector, NXLog, log4j and many others, and integrates in minutes.

With Experience you can monitor your frontend or website performance and receive alerts when end-user experience is affected by performance. Sematext Experience provides invaluable insights that keep your business in control of how happy your customers are when interacting with your website or webapp.

With Synthetics you can monitor your website uptime, API performance and availability, user journeys in your webapp, and more from a number of different locations in the world.

Sematext Cloud is a SaaS available in multiple locations, so you can choose where your data is stored. Sematext Enterprise is a non-SaaS version you can deploy on your own infrastructure.

Data shipped to Sematext is grouped into [Apps](/docs/guide/app-guide). [Integrations](/docs/integration) are ways to monitor, collect logs, and other data from numerous different types of software and tools, as well as deliver data to external systems, such as alert notifications.

## Integrations

Sematext provides over 100+ built-in integrations used to collect metrics from servers, VMs, containers, logs, services, frontend, send alert notifications, etc.

<div class="integrations-container">
  <div class="integrations-grid">
    <a href="integration/solr/"><img class="light-only" src="/docs/images/integrations/solr.svg" alt="Solr" title="Apache Solr"><img class="dark-only" src="/docs/images/integrations/solr-dark.svg" alt="Solr" title="Apache Solr"></a>
    <a href="integration/elasticsearch/"><img class="light-only" src="/docs/images/integrations/elasticsearch.svg" alt="Elasticsearch" title="Elasticsearch"><img class="dark-only" src="/docs/images/integrations/elasticsearch-dark.svg" alt="Elasticsearch" title="Elasticsearch"></a>
    <a href="integration/docker/"><img class="light-only" src="/docs/images/integrations/docker.svg" alt="Docker" title="Docker"><img class="dark-only" src="/docs/images/integrations/docker-dark.svg" alt="Docker" title="Docker"></a>
    <a href="integration/akka/"><img src="/docs/images/integrations/akka.svg" alt="Akka" title="Akka"></a>
    <a href="integration/aws/"><img class="light-only" src="/docs/images/integrations/aws.svg" alt="AWS" title="AWS - Amazon Web Services"><img class="dark-only" src="/docs/images/integrations/aws-dark.svg" alt="AWS" title="AWS - Amazon Web Services"></a>
    <a href="integration/nginx/"><img src="/docs/images/integrations/nginx.svg" alt="Nginx" title="Nginx"></a>
    <a href="integration/cassandra/"><img class="light-only" src="/docs/images/integrations/cassandra.svg" alt="Cassandra" title="Cassandra"><img class="dark-only" src="/docs/images/integrations/cassandra-dark.svg" alt="Cassandra" title="Cassandra"></a>
    <a href="integration/apache/"><img src="/docs/images/integrations/apache.svg" alt="Apache" title="Apache"></a>
    <a href="integration/tomcat/"><img src="/docs/images/integrations/tomcat.svg" alt="Tomcat" title="Tomcat"></a>
    <a href="integration/node.js/"><img src="/docs/images/integrations/nodejs-icon.svg" alt="Node.js" title="Node.js"></a>
    <a href="integration/hbase/"><img class="light-only" src="/docs/images/integrations/hbase.svg" alt="HBase" title="HBase"><img class="dark-only" src="/docs/images/integrations/hbase-dark.svg" alt="HBase" title="HBase"></a>
    <a href="integration/hadoop/"><img src="/docs/images/integrations/hadoop.svg" alt="Hadoop" title="Hadoop"></a>
    <a href="integration/kafka/"><img class="light-only" src="/docs/images/integrations/kafka.svg" alt="Kafka" title="Kafka"><img class="dark-only" src="/docs/images/integrations/kafka-dark.svg" alt="Kafka" title="Kafka"></a>
    <a href="integration/php/"><img src="/docs/images/integrations/php.svg" alt="PHP" title="PHP"></a>
    <a href="integration/jvm/"><img src="/docs/images/integrations/java.svg" alt="Java JVM" title="Java JVM"></a>
  </div>
</div>

<div class="see-all-link">
  <a href="/docs/integration/" class="md-button">See all integrations »</a>
</div>

## Agents

We also provide you with easy to install Agents that collect data about your software and send it to Sematext.

<div class="grid cards" markdown>

-   :fontawesome-solid-satellite-dish:{ .lg .middle .agent-icon } __Sematext Agent__

    ---
    
    Our main agent for collecting infrastructure and application metrics
    
    [:octicons-arrow-right-24: Learn more](/docs/agents/sematext-agent)

-   :fontawesome-brands-node-js:{ .lg .middle .node-icon } __Node.js Agent__

    ---
    
    Monitoring for Node.js applications
    
    [:octicons-arrow-right-24: Learn more](/docs/agents/node-agent)

-   :fontawesome-solid-window-maximize:{ .lg .middle .browser-icon } __Browser SDK__

    ---
    
    Real user monitoring for web applications
    
    [:octicons-arrow-right-24: Learn more](/docs/agents/browser)

-   :fontawesome-solid-mobile-screen:{ .lg .middle .mobile-icon } __Mobile SDK__

    ---
    
    Real user monitoring for mobile applications
    
    [:octicons-arrow-right-24: Learn more](/docs/agents/mobile)

</div>

But, also an open [API](/docs/api) you can use.

---

If you have questions, we're here to help. Don't hesitate to contact us at [support@sematext.com](mailto:support@sematext.com).
