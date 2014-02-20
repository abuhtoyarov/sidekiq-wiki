I hate to say it but some of your workers will raise exceptions when processing jobs.  It's true.

Sidekiq provides three critical features to handle this unfortunate eventuality:

1. **Exception notification** - Sidekiq integrates with these notification services: [Airbrake](http://airbrake.io), [Errplane](https://errplane.com/), [Exceptional](http://www.exceptional.io/), [Exceptiontrap](https://exceptiontrap.com/), [ExceptionNotifier](http://smartinez87.github.com/exception_notification/) (the exception_notification gem now), and [Honeybadger](http://honeybadger.io).  When a worker raises an error, the error and job contents will be sent to the service so that you can be notified and fix the bug. You can also add your own custom integrations, like this one for [NewRelic](https://gist.github.com/kmayer/6486818).
2. **Automatic retry** - Sidekiq will retry failures with an exponential backoff using the formula `retry_count**4 + 15` (i.e. 15, 16, 31, 96, 271, ... seconds).  It will perform 25 retries over approximately 4.5 days.  Assuming you deploy a bug fix within that time, the job will get retried and successfully processed.  After 25 times, Sidekiq will drop the job assuming that it will never be successfully processed. 
3. **Web UI** - The Sidekiq Web UI has a "Retries" tab which lists all failed jobs and allows you to run them, inspect them or delete them.

You can specify the number of retries for a particular worker if 25 is too many:

```ruby
class LessRetryableWorker
  include Sidekiq::Worker
  sidekiq_options :retry => 5 # Only five retries and then we're outta here!

  def perform(...)
  end
end
```

You can disable retry support for a particular worker:

```ruby
class NonRetryableWorker
  include Sidekiq::Worker
  sidekiq_options :retry => false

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

After retrying so many times, Sidekiq will give up and discard the job.  Before it does that, it will call the `sidekiq_retries_exhausted` hook on your Worker **if you've defined it**. The hook receives the queued message as an argument. 

Please note, defining `retries_exhausted` **as a method is deprecated** as of `2.13.0`. Use the callback hook as shown instead.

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