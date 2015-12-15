**This feature is still under development**

Sidekiq Enterprise has the ability to send queue processing metrics to Statsd for dashboards and historical reporting.

## Configuration

In your initializer, add this:

```ruby
statsd = Statsd.new('127.0.0.1', 8125)

Sidekiq.configure_server do |config|
  # statsd must be something which quacks like a statsd-ruby instance
  # history is captured every 30 seconds by default
  config.save_history(statsd, 30)
end
```

## Metrics

Sidekiq Enterprise sends the following metrics:

* Total Enqueued Size
* Total Retries Size
* Total Scheduled Size
* Total Busy Size
* Per-Queue Enqueued Size