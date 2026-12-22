title: Troubleshooting Tracing
description: Common issues and solutions for Sematext Tracing

## Troubleshooting Tracing

This guide helps you resolve common issues with Sematext Tracing, OpenTelemetry SDKs, and the Sematext Agent.

## No Traces Appearing

### Check Agent Status

=== "Linux"

    ```bash
    sudo systemctl status spm-monitor-st-agent
    sudo journalctl -u spm-monitor-st-agent -f
    ```

    Check `spm-monitor-st-agent`, not `sematext-agent`. The `sematext-agent` unit only starts and stops the agent services, so it reports `active (exited)` even when the agent itself is not running.

=== "Windows"

    ```powershell
    st-agent-amd64 windows-service status
    Get-Content "C:\Windows\System32\config\systemprofile\AppData\Local\sematext-agent\logs\st-agent.log" -Wait
    ```

=== "macOS"

    ```bash
    st-agent macos-service status
    sudo tail -f /opt/spm/spm-monitor/logs/st-agent/st-agent.log
    ```

=== "Docker"

    ```bash
    docker ps | grep sematext-agent
    docker logs sematext-agent
    ```

=== "Kubernetes"

    ```bash
    kubectl get pods -n sematext -l app=sematext-agent
    kubectl logs -n sematext -l app=sematext-agent
    ```

    Replace `sematext` with the namespace you installed the agent in.

### Verify OTLP Configuration

1. Check ports are open:

    - HTTP: Port 4338
    - gRPC: Port 4337

2. Test connectivity:

```bash
# Test HTTP endpoint
curl -i -X POST http://localhost:4338/v1/traces \
  -H "Content-Type: application/json" \
  -d '{"resourceSpans":[]}'

# Test gRPC port
nc -zv localhost 4337
```

The HTTP receiver accepts only `POST`. A `200` response means the receiver is up. A plain `curl http://localhost:4338/v1/traces` (a `GET`) returns `405 method not allowed`, which also shows the port is open. The gRPC receiver does not enable gRPC server reflection, so `grpcurl ... list` fails even when the receiver works; check that the port accepts connections instead.

!!! note
    On Linux, macOS and Windows hosts the default `otel.yml` binds the receivers to `127.0.0.1`, so only applications on the same host can reach them. To accept traces from containers or other hosts, change the `endpoint` values under `otel.traces.receiver` in `otel.yml` to `0.0.0.0:4337` and `0.0.0.0:4338`, then restart the agent.

3. Verify environment variables:

```bash
echo $OTEL_SERVICE_NAME
echo $OTEL_EXPORTER_OTLP_ENDPOINT
echo $OTEL_EXPORTER_OTLP_PROTOCOL
```

### Service Name Mismatch

The agent picks the token for each batch of spans from the `service.name` resource attribute, in this order:

1. The token group the service is mapped to with `otel services add --service-names`. The name must match exactly, including case.
2. The token group added with `otel services add --all-services`, which applies to every service without its own mapping.
3. The agent's default traces token, if one is set.

If traces from a service land in the wrong Tracing App, or nowhere, check that the name your application sends matches the mapping:

**Application:**
```javascript
// Your app sets (or OTEL_SERVICE_NAME=frontend):
const { resourceFromAttributes } = require('@opentelemetry/resources');

const resource = resourceFromAttributes({
  'service.name': 'frontend',
});
```

**Agent:**
```bash
sudo /opt/spm/spm-monitor/bin/st-agent otel services add \
  --service-names "frontend" \
  --token-group "your-group"
```

To send every service to one token group instead:
```bash
sudo /opt/spm/spm-monitor/bin/st-agent otel services add \
  --all-services \
  --token-group "your-group"
```

## Authentication Errors

### Invalid Token

1. Verify your Tracing App token in Sematext Cloud
2. Check token configuration in agent:

=== "Linux"

    ```bash
    sudo cat /opt/spm/properties/otel.yml
    ```

=== "Windows"

    In a terminal opened as Administrator:

    ```cmd
    type "C:\Program Files\Sematext Agent\properties\otel.yml"
    ```

=== "macOS"

    ```bash
    sudo cat /opt/spm/properties/otel.yml
    ```

=== "Docker"

    ```bash
    docker exec sematext-agent cat /opt/spm/properties/otel.yml
    ```

### Token Not Configured

Ensure token is added to token group:

```bash
sudo /opt/spm/spm-monitor/bin/st-agent otel token-groups add \
  --token-group "web-services" \
  --type traces \
  --token "your-traces-token"
```

## Performance Issues

### High Memory Usage

1. Check sampling rate:
```bash
# Development (100% sampling)
export OTEL_TRACES_SAMPLER=always_on

# Production (10% sampling)
export OTEL_TRACES_SAMPLER=parentbased_traceidratio
export OTEL_TRACES_SAMPLER_ARG=0.1
```

2. Reduce batch size in SDK configuration

3. Check agent resource limits (Kubernetes):
```yaml
resources:
  limits:
    memory: "512Mi"
  requests:
    memory: "256Mi"
```

### Slow Trace Export

1. Check network latency to agent
2. Verify agent isn't overloaded:
```bash
# Check CPU and memory
top | grep st-agent
```
3. Consider using gRPC instead of HTTP for better performance

## SDK-Specific Issues

### Java

**Agent not loading:**
```bash
# Verify agent file exists and is readable
ls -la opentelemetry-javaagent.jar

# Check Java version compatibility
java -version
```

**Missing traces:**
```bash
# Enable debug logging
java -javaagent:opentelemetry-javaagent.jar \
  -Dotel.javaagent.debug=true \
  -jar your-app.jar
```

### Python

**Import errors:**
```bash
# Reinstall OpenTelemetry packages
pip install --upgrade "opentelemetry-distro[otlp]"
opentelemetry-bootstrap -a install
```

**Auto-instrumentation not working:**
```bash
# Verify installation
opentelemetry-instrument --version

# Check supported libraries
pip list | grep opentelemetry
```

### Node.js

**Module not found:**
```bash
# Reinstall dependencies
npm install @opentelemetry/auto-instrumentations-node
npm install @opentelemetry/exporter-trace-otlp-http
```

**Traces not exported:**
```javascript
// Enable debug logging
const { diag, DiagConsoleLogger, DiagLogLevel } = require('@opentelemetry/api');
diag.setLogger(new DiagConsoleLogger(), DiagLogLevel.DEBUG);
```

### Go

**Compilation errors:**
```bash
# Update dependencies
go get -u go.opentelemetry.io/otel
go get -u go.opentelemetry.io/otel/exporters/otlp/otlptrace
go get -u go.opentelemetry.io/otel/exporters/otlp/otlptrace/otlptracehttp
```

**No traces sent:**
```go
// Add error handling
if err := tracerProvider.Shutdown(context.Background()); err != nil {
    log.Printf("Error shutting down tracer provider: %v", err)
}
```

### .NET

**Auto-instrumentation not working:**
```bash
# Verify profiler is enabled
echo $CORECLR_ENABLE_PROFILING  # Should be 1
echo $CORECLR_PROFILER  # Should be {918728DD-259F-4A6A-AC2B-B85E1B658318}
```

**Missing dependencies:**
```bash
# Install required packages
dotnet add package OpenTelemetry.Exporter.OpenTelemetryProtocol
dotnet add package OpenTelemetry.Extensions.Hosting
```

### Ruby

**Gems not loading:**
```bash
# Update gems
gem update opentelemetry-sdk
gem update opentelemetry-exporter-otlp
```

**Configuration not applied:**
```ruby
# Verify configuration is loaded
puts OpenTelemetry.tracer_provider.inspect
```

## Agent Configuration Issues

### OpenTelemetry Not Enabled

```bash
# Enable OpenTelemetry support
sudo /opt/spm/spm-monitor/bin/st-agent otel enable --type traces

# Restart agent
sudo systemctl restart sematext-agent
```

### Service Not Mapped

```bash
# List current services
sudo cat /opt/spm/properties/otel.yml | grep -A 5 services

# Add missing service
sudo /opt/spm/spm-monitor/bin/st-agent otel services add \
  --service-names "new-service" \
  --token-group "your-group"
```

### Wrong Port Configuration

```bash
# Check current port configuration
sudo cat /opt/spm/properties/otel.yml | grep -A 10 receivers

# Update ports if needed
sudo /opt/spm/spm-monitor/bin/st-agent otel receivers set \
  --type traces --protocol http --port 4338
```

## Docker/Kubernetes Issues

### Container Can't Connect to Agent

1. Check network connectivity:

```bash
# From the application container
nc -zv sematext-agent 4338
```

2. Find the agent Service (Kubernetes). The Helm chart names the Service after the Helm release: release `sematext-agent` gives Service `sematext-agent`, release `st-agent` gives `st-agent-sematext-agent`.
```bash
kubectl get svc -A -l app=sematext-agent
```

3. Check that the OTLP traces ports are on the Service. The Helm chart adds ports 4337 and 4338 only when both `otel.enabled` and `otel.traces.enabled` are `true`; both default to `false`.
```bash
kubectl get svc -n sematext sematext-agent -o jsonpath='{.spec.ports[*].name}'
# Expect otel-traces-grpc and otel-traces-http in the output
```

4. On a host or Docker install, check that the receivers listen on `0.0.0.0`, not `127.0.0.1` (see [Verify OTLP Configuration](#verify-otlp-configuration)).

5. Check firewall rules and network policies

### Environment Variables Not Set

**Docker Compose:**
```yaml
environment:
  - OTEL_SERVICE_NAME=your-service
  - OTEL_EXPORTER_OTLP_TRACES_ENDPOINT=http://sematext-agent:4338/v1/traces
  - OTEL_METRICS_EXPORTER=none
  - OTEL_LOGS_EXPORTER=none
```

**Kubernetes:**
```yaml
env:
- name: OTEL_SERVICE_NAME
  value: "your-service"
- name: OTEL_EXPORTER_OTLP_ENDPOINT
  value: "http://sematext-agent.sematext.svc.cluster.local:4338"
- name: OTEL_EXPORTER_OTLP_PROTOCOL
  value: "http/protobuf"
```

Use the Service name and namespace from `kubectl get svc -A -l app=sematext-agent`.

## Database Tracing

### SQL Query Visibility

How query text appears in traces depends on the instrumentation library:

- Parameterized queries (e.g., `SELECT * FROM users WHERE id = ?`) are shown as written
- Query parameter values are not captured by default
- Some instrumentations replace literal values in non-parameterized queries with `?` placeholders (the Java agent does this by default). Others record the query text as sent, literals included. Check your language's instrumentation before sending queries with sensitive literals.

Example with sanitization on:

- Original query: `SELECT * FROM users WHERE email = 'john@example.com' AND status = 'active'`
- In traces: `SELECT * FROM users WHERE email = ? AND status = ?`

### Missing Database Operations

If database operations aren't appearing in traces:

1. Verify database instrumentation is loaded:

   - Java: Database drivers are auto-instrumented
   - Python: `opentelemetry-instrumentation-sqlalchemy`, `opentelemetry-instrumentation-psycopg2`, etc.
   - Node.js: `@opentelemetry/instrumentation-mysql`, `@opentelemetry/instrumentation-pg`, etc.
   - Go: Requires manual instrumentation or `otelsql` wrapper

2. Check supported databases:

   - PostgreSQL, MySQL, MariaDB, MongoDB, Redis, Memcached
   - Most JDBC drivers (Java)
   - Most database clients with OpenTelemetry instrumentation libraries

3. Common issues:

   - ORM queries may need additional instrumentation
   - Connection pooling libraries might need specific instrumentation
   - Native database drivers may not be auto-instrumented

### Database Performance Troubleshooting

To identify slow queries in traces:

1. Filter by operation type:

   - Look for spans with a `db.system.name` attribute (postgresql, mysql, etc.)
   - Filter by `db.operation.name` (SELECT, INSERT, UPDATE, DELETE)

2. Analyze query patterns:

   - Check `db.query.text` for query structure
   - Look for N+1 query problems (many similar queries in sequence)
   - Identify missing indexes (slow SELECT operations)

3. Connection issues:

   - High latency on connection acquisition spans
   - Many short-lived connections (connection pool exhaustion)

### Database Span Attributes

Common database attributes you'll see:

- `db.system.name`: Database type (postgresql, mysql, mongodb, redis)
- `db.namespace`: Database or schema name
- `db.collection.name`: Table or collection name
- `db.operation.name`: Operation type (SELECT, INSERT, findAndModify, etc.)
- `db.query.text`: Query text
- `db.query.summary`: Short summary of the query, such as `SELECT users`
- `db.response.status_code`: Database error code, when the operation fails
- `server.address`: Database host
- `server.port`: Database port

## Common Error Messages

### "Connection refused"
- Agent not running
- Wrong endpoint URL
- Firewall blocking connection

### Traces accepted by the agent but missing in Sematext Cloud

The agent's OTLP receiver does not check tokens, so your application never gets an authentication error from it. A missing or wrong token shows up in the agent log, when the agent sends traces to Sematext Cloud. Check for:

- No token group mapped to the service, and no `--all-services` group or default traces token
- Token group without a `traces` token (added with `--type logs` or `--type metrics` only)
- Logs or monitoring token used as the traces token
- Typo or case difference between `service.name` and the `--service-names` mapping

### "Deadline exceeded"
- Network timeout
- Agent overloaded
- Increase timeout in SDK configuration

## Getting Help

If these troubleshooting steps don't resolve your issue:

1. Check agent logs for detailed error messages
2. Enable debug logging in your OpenTelemetry SDK
3. Verify configuration against the [SDK documentation](/docs/tracing/sdks/)
4. Contact support at support@sematext.com with:

    - Agent version
    - SDK language and version
    - Error messages and logs
    - Configuration details

## Related Documentation

- [Sematext Tracing quick start](/docs/tracing/#quick-start)
- [OpenTelemetry SDKs](/docs/tracing/sdks/)
- [Agent Configuration](/docs/agents/sematext-agent/opentelemetry/)
- [Creating a Tracing App](/docs/tracing/create-tracing-app/)