Sidekiq Enterprise has the ability to send queue processing metrics to Statsd for dashboards and historical reporting.

## Configuration

### Configure a Statsd client

See the [[Pro Metrics]] page for how to tell Sidekiq about your Statsd server.

### Enable History

In your initializer, add this:

```ruby
Sidekiq.configure_server do |config|
  # history is captured every 30 seconds by default
  config.retain_history(30)
end
```

## Metrics

Sidekiq Enterprise sends the following metrics:

* $PREFIX.processed - Number of job executions completed (success or failure)
* $PREFIX.failures - Number of job executions which raised an error
* $PREFIX.enqueued - Total Size of all known queues
* $PREFIX.retries - Total Retries Size
* $PREFIX.dead - Total Dead Size
* $PREFIX.scheduled - Total Scheduled Size
* $PREFIX.busy - Total Busy Size
* $PREFIX.queue.size (with tag `queue:#{x}`) - Current Size of queue x
* $PREFIX.queue.latency (with tag `queue:default`) - Latency of the Default Queue

The prefix was `sidekiq.` in Sidekiq Enterprise \< 8 and changed to `history.` in Sidekiq Enterprise 8+. This was changed to avoid users seeing doubled naming like `sidekiq.sidekiq.busy` when using `sidekiq` for the namespace.

## Namespace

Any namespace passed to the client configuration will be prepended to each metric, e.g. this code will create metrics which look like "myapp.history.busy" tagged with "service:sidekiq":

```ruby
Sidekiq.configure_server do |config|
  config.dogstatsd = -> {
    Datadog::Statsd.new("localhost", 8125,
      namespace: Rails.application.name,
      tags: ["service:sidekiq", "env:#{config[:environment]}"])
  }
end
```

Where possible we recommend reading and following the [Datadog best practices for tagging](https://docs.datadoghq.com/getting_started/tagging/unified_service_tagging/).

## Custom

Notice above that latency is not gathered for every queue because it is a relatively expensive operation. You can add custom history metrics by passing a block to retain_history which collects more metrics, including any further important queue latencies. Here we are adding the latency for the `bulk` and `critical` queues:

```ruby
Sidekiq.configure_server do |config|
  config.retain_history(30) do |s|
    s.batch do |b|
      %w(bulk critical).each do |qname|
        q = Sidekiq::Queue.new(qname)
        b.gauge("history.queue.latency", q.latency, tags: ["queue:#{qname}"])
      end
    end
  end
end
```

The block will be passed a Statsd instance which quacks like the normal statsd client, e.g. [dogstatsd-ruby](https://github.com/DataDog/dogstatsd-ruby).
