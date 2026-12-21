title: Ruby OpenTelemetry SDK for Sematext Tracing
description: Complete guide to instrumenting Ruby applications with OpenTelemetry for Sematext Tracing, plus sending OpenTelemetry metrics and logs

## Ruby OpenTelemetry SDK

This guide covers how to instrument Ruby applications with OpenTelemetry to send traces to Sematext Tracing. It also shows how to send [metrics](#metrics) and [logs](#logs) from the same application through the Sematext Agent.

The OpenTelemetry Ruby SDK requires **Ruby 3.3 or newer**. Automatic instrumentation is available for Rails, Sinatra, Rack, ActiveRecord, the common database drivers and HTTP clients, Sidekiq and many other libraries, so most applications only need a few lines of setup before adding custom spans where they want more detail.

The Sematext Agent receives each signal on its own port:

| Signal | Agent HTTP port | OTLP/HTTP endpoint |
|---|---|---|
| Traces | 4338 | `http://localhost:4338/v1/traces` |
| Metrics | 4318 | `http://localhost:4318/v1/metrics` |
| Logs | 4328 | `http://localhost:4328/v1/logs` |

The Ruby OTLP exporters send OTLP over HTTP (`http/protobuf`). They do not support gRPC.

## Basic Setup

### 1. Add OpenTelemetry Gems to Your Gemfile

```ruby
gem 'opentelemetry-sdk'
gem 'opentelemetry-exporter-otlp'
gem 'opentelemetry-instrumentation-all'
```

Or for specific instrumentations:
```ruby
gem 'opentelemetry-sdk'
gem 'opentelemetry-exporter-otlp'
gem 'opentelemetry-instrumentation-rails'
gem 'opentelemetry-instrumentation-net_http'
```

`opentelemetry-instrumentation-rails` pulls in the Action Pack, Action View, Action Mailer, Active Record, Active Job, Active Storage and Active Support instrumentation gems, so they do not need to be listed separately. Enable them with `c.use_all` (see below).

### 2. Install Gems

```bash
bundle install
```

### 3. Point the Exporter at the Sematext Agent

```bash
export OTEL_SERVICE_NAME=your-service-name
export OTEL_EXPORTER_OTLP_TRACES_ENDPOINT=http://localhost:4338/v1/traces
```

A per-signal endpoint such as `OTEL_EXPORTER_OTLP_TRACES_ENDPOINT` is used exactly as written, so it must include the `/v1/traces` path.

### 4. Initialize OpenTelemetry

```ruby
require 'opentelemetry/sdk'
require 'opentelemetry/exporter/otlp'
require 'opentelemetry/instrumentation/all'

OpenTelemetry::SDK.configure do |c|
  c.service_version = '1.0.0'
  c.use_all # enable every instrumentation whose library is loaded
end
```

With no span processor added in code, the SDK reads `OTEL_TRACES_EXPORTER` (default `otlp`) and exports through a batch span processor to the endpoint set above.

The batch span processor exports every 5 seconds. To avoid losing the last spans of a short-lived process, call `OpenTelemetry.tracer_provider.shutdown` before it exits, for example in an `at_exit` block. In a classic-style Sinatra app use Sinatra's `on_stop` hook instead: Sinatra starts the server from its own `at_exit`, so an `at_exit` registered later runs first and shuts the SDK down before any request is served.

To set the endpoint in code instead, add the processor yourself. An `endpoint:` passed to the exporter is also used exactly as written, so include the `/v1/traces` path:

```ruby
OpenTelemetry::SDK.configure do |c|
  c.service_name = 'your-service-name'
  c.service_version = '1.0.0'
  c.use_all

  c.add_span_processor(
    OpenTelemetry::SDK::Trace::Export::BatchSpanProcessor.new(
      OpenTelemetry::Exporter::OTLP::Exporter.new(
        endpoint: 'http://localhost:4338/v1/traces'
      )
    )
  )
end
```

## Rails Application

### Configuration for Rails

Create an initializer `config/initializers/opentelemetry.rb`:

```ruby
require 'opentelemetry/sdk'
require 'opentelemetry/exporter/otlp'
require 'opentelemetry/instrumentation/rails'
require 'opentelemetry/instrumentation/net/http'

OpenTelemetry::SDK.configure do |c|
  c.service_name = Rails.application.class.module_parent_name.underscore
  c.service_version = '1.0.0'

  # Merged with service.name and service.version set above
  c.resource = OpenTelemetry::SDK::Resources::Resource.create(
    # .to_s: attribute values must be plain Strings, and Rails.env is a String subclass.
    # Sematext reads deployment.environment, not the newer deployment.environment.name.
    'deployment.environment' => Rails.env.to_s
  )

  # Installs every loaded instrumentation: Action Pack, Action View,
  # Active Record, Active Job, Active Support, Net::HTTP and so on.
  # c.use 'OpenTelemetry::Instrumentation::Rails' alone installs none of them.
  c.use_all

  c.add_span_processor(
    OpenTelemetry::SDK::Trace::Export::BatchSpanProcessor.new(
      OpenTelemetry::Exporter::OTLP::Exporter.new(
        endpoint: 'http://localhost:4338/v1/traces'
      )
    )
  )
end
```

### Rails Controller Example

```ruby
class UsersController < ApplicationController
  def show
    tracer = OpenTelemetry.tracer_provider.tracer('users-controller')

    tracer.in_span('get-user-action') do |span|
      user_id = params[:id]
      span.set_attribute('user.id', user_id)

      begin
        @user = User.find(user_id)
        span.set_attribute('user.found', true)

        render json: { user: @user }
      rescue ActiveRecord::RecordNotFound => e
        span.set_attribute('user.found', false)
        span.record_exception(e)
        span.status = OpenTelemetry::Trace::Status.error('User not found')

        render json: { error: 'User not found' }, status: :not_found
      rescue StandardError => e
        span.record_exception(e)
        span.status = OpenTelemetry::Trace::Status.error(e.message)

        render json: { error: 'Internal server error' }, status: :internal_server_error
      end
    end
  end
end
```

The Action Pack instrumentation already creates the request span with the route, HTTP method and status code. A custom span such as `get-user-action` becomes its child and adds business-level detail.

### Rails Model with Custom Spans

```ruby
class User < ApplicationRecord
  def self.find_with_caching(id)
    tracer = OpenTelemetry.tracer_provider.tracer('user-model')

    tracer.in_span('find-user-with-cache') do |span|
      span.set_attribute('user.id', id)

      # Check cache first
      cached_user = Rails.cache.read("user:#{id}")

      if cached_user
        span.set_attribute('cache.hit', true)
        span.add_event('Cache hit for user')
        next cached_user
      end

      span.set_attribute('cache.hit', false)
      span.add_event('Cache miss, querying database')

      user = find(id)

      # Cache the result
      Rails.cache.write("user:#{id}", user, expires_in: 1.hour)
      span.add_event('User cached for future requests')

      user
    end
  end

  def update_profile(attributes)
    tracer = OpenTelemetry.tracer_provider.tracer('user-model')

    tracer.in_span('update-user-profile') do |span|
      span.set_attribute('user.id', id)
      span.set_attribute('attributes.count', attributes.keys.size)

      transaction do
        update!(attributes)
        span.add_event('Profile updated successfully')
      end
    end
  end
end
```

`in_span` records any exception raised in the block, sets the span status to error, ends the span and re-raises, so a `rescue` is only needed when you want to handle the error yourself.

## Sinatra Application

### Basic Sinatra Setup

```ruby
require 'sinatra'
require 'json'
require 'opentelemetry/sdk'
require 'opentelemetry/exporter/otlp'
require 'opentelemetry/instrumentation/sinatra'

# Configure OpenTelemetry
OpenTelemetry::SDK.configure do |c|
  c.service_name = 'sinatra-api'
  c.use 'OpenTelemetry::Instrumentation::Sinatra'

  c.add_span_processor(
    OpenTelemetry::SDK::Trace::Export::BatchSpanProcessor.new(
      OpenTelemetry::Exporter::OTLP::Exporter.new(
        endpoint: 'http://localhost:4338/v1/traces'
      )
    )
  )
end

get '/users/:id' do
  tracer = OpenTelemetry.tracer_provider.tracer('sinatra-api')

  tracer.in_span('get-user-sinatra') do |span|
    user_id = params[:id]
    span.set_attribute('user.id', user_id)

    begin
      user = fetch_user(user_id)
      content_type :json
      { user: user }.to_json
    rescue StandardError => e
      span.record_exception(e)
      span.status = OpenTelemetry::Trace::Status.error(e.message)
      status 500
      { error: 'Internal server error' }.to_json
    end
  end
end

def fetch_user(user_id)
  tracer = OpenTelemetry.tracer_provider.tracer('sinatra-api')

  tracer.in_span('fetch-user') do |span|
    span.set_attribute('user.id', user_id)

    # Simulate database call
    sleep(0.1)

    { id: user_id, name: 'John Doe', email: 'john@example.com' }
  end
end
```

The Sinatra instrumentation records the HTTP method, route and status code on the request span, so the custom spans above only carry application data.

## Manual Instrumentation

### Creating Spans Manually

```ruby
tracer = OpenTelemetry.tracer_provider.tracer('my-service')

tracer.in_span('business-operation') do |span|
  span.set_attribute('operation.type', 'data-processing')
  span.set_attribute('input.size', data.size)

  result = process_data(data)

  span.set_attribute('result.count', result.length)
  span.add_event('Processing completed successfully')

  result
end
```

### Nested Spans

```ruby
def complex_operation(data)
  tracer = OpenTelemetry.tracer_provider.tracer('my-service')

  tracer.in_span('complex-operation') do |parent_span|
    parent_span.set_attribute('data.type', data.class.name)

    # Step 1: Validation
    tracer.in_span('validate-data') do |validation_span|
      validation_span.set_attribute('validation.rules', 'required,format,length')
      validate_data(data)
      validation_span.add_event('Data validation passed')
    end

    # Step 2: Processing
    tracer.in_span('process-data') do |processing_span|
      processing_span.set_attribute('processing.algorithm', 'v2')
      result = transform_data(data)
      processing_span.set_attribute('processing.output_size', result.size)
      result
    end
  end
end
```

## Database Instrumentation

### Available Instrumentation Gems

```ruby
# Add to Gemfile
gem 'opentelemetry-instrumentation-active_record'  # ActiveRecord
gem 'opentelemetry-instrumentation-mysql2'         # MySQL
gem 'opentelemetry-instrumentation-trilogy'        # MySQL (Trilogy)
gem 'opentelemetry-instrumentation-pg'             # PostgreSQL
gem 'opentelemetry-instrumentation-redis'          # Redis
gem 'opentelemetry-instrumentation-mongo'          # MongoDB
```

### SQL Statement Capture

The database driver instrumentations (`pg`, `mysql2`, `trilogy`) record the SQL statement on each span. By default literal values are obfuscated. Use `db_statement` to change that:

```ruby
OpenTelemetry::SDK.configure do |c|
  # :obfuscate (default) replaces literals with '?', :include keeps the
  # full statement (be careful with sensitive data), :omit drops it
  c.use 'OpenTelemetry::Instrumentation::PG', { db_statement: :obfuscate }
  c.use 'OpenTelemetry::Instrumentation::Mysql2', { db_statement: :obfuscate }
end
```

### Custom Database Spans

```ruby
class UserRepository
  def find_with_tracing(id)
    tracer = OpenTelemetry.tracer_provider.tracer('user-repository')

    tracer.in_span('SELECT users', kind: :client) do |span|
      span.set_attribute('db.system.name', 'postgresql')
      span.set_attribute('db.operation.name', 'SELECT')
      span.set_attribute('db.collection.name', 'users')
      span.set_attribute('user.id', id)

      begin
        user = User.find(id)
        span.set_attribute('user.found', true)
        user
      rescue ActiveRecord::RecordNotFound
        span.set_attribute('user.found', false)
        span.add_event('User not found in database')
        raise
      end
    end
  end
end
```

The attribute names follow the stable OpenTelemetry [database semantic conventions](https://opentelemetry.io/docs/specs/semconv/database/database-spans/). Span duration is recorded automatically, so there is no need for a separate duration attribute.

## HTTP Client Instrumentation

### Net::HTTP

```ruby
# Automatically instrumented when using the net_http instrumentation
require 'opentelemetry/instrumentation/net/http'

OpenTelemetry::SDK.configure do |c|
  c.use 'OpenTelemetry::Instrumentation::Net::HTTP'
end

# Usage - automatically traced
uri = URI('https://api.example.com/users/123')
response = Net::HTTP.get_response(uri)
```

### HTTP Semantic Conventions

The HTTP instrumentations (Net::HTTP, Faraday, HTTPX, Rack and the frameworks built on it) emit the stable OpenTelemetry HTTP attribute names, such as `http.request.method`, `http.response.status_code`, `url.full` and `url.path`. Use the same names on custom spans so they line up with the instrumented ones. The older names (`http.method`, `http.status_code`, `http.url`) are only emitted when `OTEL_SEMCONV_STABILITY_OPT_IN` is set to `old` or `http/dup`, which upstream has deprecated.

### Custom HTTP Client Spans

```ruby
require 'httparty'

class ApiClient
  include HTTParty
  base_uri 'https://api.example.com'

  def self.fetch_user_profile(user_id)
    tracer = OpenTelemetry.tracer_provider.tracer('api-client')

    tracer.in_span('fetch-external-user-profile') do |span|
      span.set_attribute('user.id', user_id)

      response = get("/users/#{user_id}")
      span.set_attribute('http.response.status_code', response.code)

      unless response.success?
        span.status = OpenTelemetry::Trace::Status.error("HTTP #{response.code}")
        raise "HTTP Error: #{response.code}"
      end

      response.parsed_response
    end
  end
end
```

HTTParty is built on Net::HTTP, so with the Net::HTTP instrumentation enabled the outgoing request gets its own client span (with `url.full` and `http.request.method`) as a child of `fetch-external-user-profile`.

## Background Jobs

### Sidekiq Integration

```ruby
# Add to Gemfile
gem 'opentelemetry-instrumentation-sidekiq'

# Configure
OpenTelemetry::SDK.configure do |c|
  c.use 'OpenTelemetry::Instrumentation::Sidekiq'
end

# Job class
class UserNotificationJob
  include Sidekiq::Job

  def perform(user_id, message)
    tracer = OpenTelemetry.tracer_provider.tracer('sidekiq-job')

    tracer.in_span('send-user-notification') do |span|
      span.set_attribute('user.id', user_id)

      user = User.find(user_id)
      send_notification(user, message)

      span.add_event('Notification sent successfully')
    end
  end

  private

  def send_notification(user, message)
    # Notification logic here
    sleep(0.5) # Simulate API call
  end
end
```

The Sidekiq instrumentation propagates trace context from the code that enqueues a job to the job itself, and records the queue name and job class on the job's span.

## Metrics

The Ruby metrics SDK is still pre-1.0 (`opentelemetry-metrics-sdk` 0.x), so its API may change between releases. Metrics go to the Sematext Agent on port 4318.

```ruby
# Add to Gemfile
gem 'opentelemetry-metrics-sdk'
gem 'opentelemetry-exporter-otlp-metrics'
```

```bash
export OTEL_EXPORTER_OTLP_METRICS_ENDPOINT=http://localhost:4318/v1/metrics
```

### Meter Provider Setup

Require the metrics gems before calling `OpenTelemetry::SDK.configure`. The SDK then reads `OTEL_METRICS_EXPORTER` (default `otlp`) and exports through a periodic reader, every 60 seconds by default (`OTEL_METRIC_EXPORT_INTERVAL`, in milliseconds).

```ruby
require 'opentelemetry/sdk'
require 'opentelemetry-metrics-sdk'
require 'opentelemetry/exporter/otlp'
require 'opentelemetry/exporter/otlp_metrics'

OpenTelemetry::SDK.configure do |c|
  c.service_name = 'my-ruby-service'
end
```

### Creating Metrics

```ruby
meter = OpenTelemetry.meter_provider.meter('my-ruby-service')

request_count = meter.create_counter(
  'app.requests',
  unit: '{request}',
  description: 'Number of handled requests'
)
request_duration = meter.create_histogram(
  'app.request.duration',
  unit: 's',
  description: 'Request duration'
)

route = '/users/:id'
start = Process.clock_gettime(Process::CLOCK_MONOTONIC)
# ... handle the request ...
attrs = { 'http.route' => route }
request_count.add(1, attributes: attrs)
request_duration.record(Process.clock_gettime(Process::CLOCK_MONOTONIC) - start, attributes: attrs)
```

> Keep attribute values bounded. Attributes such as a user ID or a raw URL create a new time series per value, which inflates cardinality quickly. Use the route pattern (`/users/:id`) rather than the resolved path (`/users/12345`).

Before the process exits, call `OpenTelemetry.meter_provider.force_flush` and then `OpenTelemetry.meter_provider.shutdown`. With `opentelemetry-metrics-sdk` 0.24, `shutdown` on its own can drop the metrics recorded since the last export, which matters most for short-lived scripts and jobs. See [OpenTelemetry Metrics](/docs/integration/opentelemetry-monitoring/) for the reports and alerts built on OpenTelemetry metrics.

## Logs

The Ruby logs SDK is also pre-1.0 (`opentelemetry-logs-sdk` 0.x). Logs go to the Sematext Agent on port 4328. Each log record emitted while a span is active carries that span's `trace_id` and `span_id`, which is what lets you jump from a log line to its trace in Sematext.

```ruby
# Add to Gemfile
gem 'opentelemetry-logs-sdk'
gem 'opentelemetry-exporter-otlp-logs'
gem 'opentelemetry-instrumentation-logger'  # bridge for Ruby's Logger (and Rails.logger)
```

```bash
export OTEL_EXPORTER_OTLP_LOGS_ENDPOINT=http://localhost:4328/v1/logs
```

### Logger Provider Setup

As with metrics, require the logs gems before `OpenTelemetry::SDK.configure`. The SDK reads `OTEL_LOGS_EXPORTER` (default `otlp`) and exports through a batch log record processor.

```ruby
require 'logger'
require 'opentelemetry/sdk'
require 'opentelemetry-logs-sdk'
require 'opentelemetry/exporter/otlp'
require 'opentelemetry/exporter/otlp_logs'
require 'opentelemetry/instrumentation/logger'

OpenTelemetry::SDK.configure do |c|
  c.service_name = 'my-ruby-service'
  c.use 'OpenTelemetry::Instrumentation::Logger'
end
```

### Logging with Trace Correlation

With the Logger instrumentation enabled, every `Logger` instance (including `Rails.logger`) keeps writing where it did before and also emits each line as an OpenTelemetry log record:

```ruby
logger = Logger.new($stdout)
tracer = OpenTelemetry.tracer_provider.tracer('my-ruby-service')

tracer.in_span('fetch-user') do
  # Exported with the trace_id and span_id of 'fetch-user'
  logger.info('fetching user 42')
end

# Exported too, but not correlated with any trace
logger.info('outside any span')
```

Call `OpenTelemetry.logger_provider.shutdown` before the process exits so buffered log records are exported. See [OpenTelemetry Logs](/docs/integration/opentelemetry-logs/) for the log reports and for how logs connect to traces.

## Configuration Options

### Environment Variables

The SDK and exporters read the standard `OTEL_*` variables, so endpoints do not need to be hardcoded:

```bash
export OTEL_SERVICE_NAME=my-ruby-service
# Sematext reads deployment.environment, not the newer deployment.environment.name
export OTEL_RESOURCE_ATTRIBUTES=service.version=1.0.0,deployment.environment=production,team=backend
export OTEL_EXPORTER_OTLP_PROTOCOL=http/protobuf

# The Sematext Agent listens on a DIFFERENT PORT PER SIGNAL, so set each
# endpoint rather than a single shared OTEL_EXPORTER_OTLP_ENDPOINT.
# Per-signal endpoints are used as written: include the /v1/<signal> path.
export OTEL_EXPORTER_OTLP_TRACES_ENDPOINT=http://localhost:4338/v1/traces
export OTEL_EXPORTER_OTLP_METRICS_ENDPOINT=http://localhost:4318/v1/metrics
export OTEL_EXPORTER_OTLP_LOGS_ENDPOINT=http://localhost:4328/v1/logs

# Sample 10% of new traces, follow the parent's decision otherwise
export OTEL_TRACES_SAMPLER=parentbased_traceidratio
export OTEL_TRACES_SAMPLER_ARG=0.1
```

> There is no `OTEL_SERVICE_VERSION` variable. Set `service.version` through `OTEL_RESOURCE_ATTRIBUTES` as shown above.
>
> Only the generic `OTEL_EXPORTER_OTLP_ENDPOINT` has `/v1/traces`, `/v1/metrics` or `/v1/logs` appended to it. Because the Sematext Agent uses a different port per signal, one generic endpoint cannot serve all three.

### Advanced Configuration

```ruby
require 'socket'

OpenTelemetry::SDK.configure do |c|
  c.service_name = ENV.fetch('OTEL_SERVICE_NAME', 'ruby-app')
  c.service_version = '1.0.0'

  # Custom resource attributes, merged with service.name and service.version
  c.resource = OpenTelemetry::SDK::Resources::Resource.create(
    'deployment.environment' => ENV.fetch('RAILS_ENV', 'development'),
    'host.name' => Socket.gethostname
  )

  # Configure span processors
  c.add_span_processor(
    OpenTelemetry::SDK::Trace::Export::BatchSpanProcessor.new(
      OpenTelemetry::Exporter::OTLP::Exporter.new(
        endpoint: ENV.fetch('OTEL_EXPORTER_OTLP_TRACES_ENDPOINT', 'http://localhost:4338/v1/traces'),
        timeout: 10 # seconds
      ),
      # Batch processor configuration (these are the defaults)
      max_queue_size: 2048,
      max_export_batch_size: 512,
      schedule_delay: 5_000,    # milliseconds
      exporter_timeout: 30_000  # milliseconds
    )
  )
end
```

Sampling is configured with `OTEL_TRACES_SAMPLER` and `OTEL_TRACES_SAMPLER_ARG` (see above). To set the sampler in code, assign it on the tracer provider after `configure`:

```ruby
OpenTelemetry.tracer_provider.sampler =
  OpenTelemetry::SDK::Trace::Samplers.parent_based(
    root: OpenTelemetry::SDK::Trace::Samplers.trace_id_ratio_based(0.1)
  )
```

## Available Instrumentation Gems

`opentelemetry-instrumentation-all` bundles all of these. List them individually to keep the dependency set small.

```ruby
# Core gems
gem 'opentelemetry-sdk'
gem 'opentelemetry-exporter-otlp'

# Web frameworks
gem 'opentelemetry-instrumentation-rails'
gem 'opentelemetry-instrumentation-sinatra'
gem 'opentelemetry-instrumentation-rack'
gem 'opentelemetry-instrumentation-grape'

# Databases
gem 'opentelemetry-instrumentation-active_record'
gem 'opentelemetry-instrumentation-mysql2'
gem 'opentelemetry-instrumentation-trilogy'
gem 'opentelemetry-instrumentation-pg'
gem 'opentelemetry-instrumentation-redis'
gem 'opentelemetry-instrumentation-mongo'

# HTTP clients
gem 'opentelemetry-instrumentation-net_http'
gem 'opentelemetry-instrumentation-faraday'
gem 'opentelemetry-instrumentation-httpx'
gem 'opentelemetry-instrumentation-restclient'

# Background jobs
gem 'opentelemetry-instrumentation-sidekiq'
gem 'opentelemetry-instrumentation-active_job'
gem 'opentelemetry-instrumentation-delayed_job'

# Logging
gem 'opentelemetry-instrumentation-logger'

# Other libraries
gem 'opentelemetry-instrumentation-aws_sdk'
gem 'opentelemetry-instrumentation-bunny'  # RabbitMQ
gem 'opentelemetry-instrumentation-graphql'
```

## Troubleshooting

### Debug Configuration

```ruby
# Enable debug logging
require 'logger'

OpenTelemetry.logger = Logger.new($stdout)
OpenTelemetry.logger.level = Logger::DEBUG

# Print spans to the console as well
OpenTelemetry::SDK.configure do |c|
  c.add_span_processor(
    OpenTelemetry::SDK::Trace::Export::SimpleSpanProcessor.new(
      OpenTelemetry::SDK::Trace::Export::ConsoleSpanExporter.new
    )
  )
end
```

Alternatively, `OTEL_TRACES_EXPORTER=console` prints spans instead of exporting them, and `OTEL_TRACES_EXPORTER=otlp,console` does both.

### Common Issues

**No Traces Appearing**

- Verify the Sematext Agent is running and its OpenTelemetry traces receiver is enabled
- Check that `OTEL_EXPORTER_OTLP_TRACES_ENDPOINT`, or the `endpoint:` passed to the exporter, ends with `/v1/traces`
- Ensure the gems are installed and the instrumentation is enabled with `c.use` or `c.use_all`
- Look for `OpenTelemetry error` lines in the application log: export failures are logged there

**Memory Issues**
```ruby
# Configure batch processor with smaller settings
c.add_span_processor(
  OpenTelemetry::SDK::Trace::Export::BatchSpanProcessor.new(
    exporter,
    max_queue_size: 512,
    max_export_batch_size: 128
  )
)
```

### Verification Script

```ruby
# test_tracing.rb
require 'opentelemetry/sdk'

OpenTelemetry::SDK.configure do |c|
  c.service_name = 'test-service'
  c.add_span_processor(
    OpenTelemetry::SDK::Trace::Export::SimpleSpanProcessor.new(
      OpenTelemetry::SDK::Trace::Export::ConsoleSpanExporter.new
    )
  )
end

tracer = OpenTelemetry.tracer_provider.tracer('test-tracer')

tracer.in_span('test-span') do |span|
  span.set_attribute('test.attribute', 'test-value')
  puts 'Test span created'
end
```

## Best Practices

### Span Management

```ruby
# Use in_span for automatic span lifecycle management
tracer.in_span('operation-name') do |span|
  # Work here - span is automatically ended
end

# Manual span management (use with caution)
span = tracer.start_span('manual-span')
begin
  # Work here
ensure
  span.finish
end
```

### Error Handling

```ruby
begin
  # Business logic
rescue StandardError => e
  span.record_exception(e)
  span.status = OpenTelemetry::Trace::Status.error(e.message)
  raise
end
```

### Attributes and Events

```ruby
# Set attributes
span.set_attribute('user.id', user_id)
span.set_attribute('cart.item_count', items.size)

# Add events
span.add_event('Operation started')
span.add_event('Validation completed', attributes: { 'validation.result' => 'passed' })

# Avoid sensitive data
# span.set_attribute('password', secret) # Don't do this
```

## Next Steps

- [Configure Sematext Agent](/docs/agents/sematext-agent/opentelemetry/)
- [Explore Traces](/docs/tracing/reports/explorer/)
- [Set Up Alerts](/docs/tracing/alerts/creating-alerts/)
- [OpenTelemetry Metrics](/docs/integration/opentelemetry-monitoring/)
- [OpenTelemetry Logs](/docs/integration/opentelemetry-logs/)
- [Other SDK Languages](/docs/tracing/sdks/)

## Related Documentation

- [OpenTelemetry Ruby Documentation](https://opentelemetry.io/docs/languages/ruby/)
- [Ruby Instrumentation Libraries](https://opentelemetry.io/docs/languages/ruby/libraries/)
- [Troubleshooting Guide](/docs/tracing/troubleshooting/)
