I hate to say it but some of your workers will raise exceptions when processing jobs.  It's true.

Sidekiq has a number of features to handle errors of all types.  Note this page covers Sidekiq 3.0.

## Error Handlers

Gems can attach to Sidekiq's global error handlers so they will be informed any time there is an error inside Sidekiq.  Error services like Airbrake, BugSnag, Honeybadger, Rollbar, Sentry, etc should all provide integration automatically by including their gem within your application's Gemfile.

You can create your own error handler by providing something with responds to `call(exception, context_hash)`:

```ruby
Sidekiq.configure_server do |config|
  config.error_handlers << Proc.new {|ex,ctx_hash| MyErrorService.notify(ex, ctx_hash) }
end
```

## Automatic job retry

Sidekiq will retry failures with an exponential backoff using the formula `retry_count**4 + 15` (i.e. 15, 16, 31, 96, 271, ... seconds).  It will perform 25 retries over approximately 21 days.  Assuming you deploy a bug fix within that time, the job will get retried and successfully processed.  After 25 times, Sidekiq will move that job to the Dead Job queue, assuming that it will need manual intervention to work.

## Web UI

The Sidekiq Web UI has a "Retries" and "Dead" tab which lists failed jobs and allows you to run them, inspect them or delete them.

## Dead Job Queue

Sidekiq 3.0 introduces this feature, a queue for jobs which have failed all their retries.  Sidekiq will not retry those jobs, you must manually retry them via the UI.  The dead job queue is limited to 10,000 jobs or 6 months so it doesn't grow infinitely.  **Only jobs configured with 0 or greater retries will go to the Dead Job Queue.**  Use `:retry => false` if you want a particular type of job to be completely ephemeral: no retries or death.

## Configuration

You can specify the number of retries for a particular worker if 25 is too many:

```ruby
class LessRetryableWorker
  include Sidekiq::Worker
  sidekiq_options :retry => 5 # Only five retries and then to the Dead Job Queue

  def perform(...)
  end
end
```

You can disable retry support for a particular worker:

```ruby
class NonRetryableWorker
  include Sidekiq::Worker
  sidekiq_options :retry => false # job will be discarded immediately if failed

  def perform(...)
  end
end
```

The retry delay can be customized using `sidekiq_retry_in`, if needed.

```ruby
class WorkerWithCustomRetry
  include Sidekiq::Worker
  sidekiq_options :retry => 5

  # The current retry count is yielded. The return value of the block must be 
  # an integer. It is used as the delay, in seconds. 
  sidekiq_retry_in do |count|
    10 * (count + 1) # (i.e. 10, 20, 30, 40)
  end

  def perform(...)
  end
end
```

After retrying so many times, Sidekiq will call the `sidekiq_retries_exhausted` hook on your Worker **if you've defined it**. The hook receives the queued message as an argument. 

```ruby
class FailingWorker
  include Sidekiq::Worker

  sidekiq_retries_exhausted do |msg|
    Sidekiq.logger.warn "Failed #{msg['class']} with #{msg['args']}: #{msg['error_message']}"
  end
  
  def perform(*args)
    raise "or I don't work"
  end
end
```

## Process Crashes

If the Sidekiq process segfaults or crashes the Ruby VM, any messages that were being processed are lost.  [Sidekiq Pro](http://sidekiq.org/pro) offers a [reliable queueing](Reliability) feature which can recover from process crashes.