I hate to say it but some of your workers will raise exceptions when processing messages.  It's true.

Sidekiq provides three critical features to handle this unfortunate eventuality:

1. **Exception notification** - Sidekiq integrates with these notification services: [Airbrake](http://airbrake.io), [Exceptional](http://www.exceptional.io/), [ExceptionNotifier](http://smartinez87.github.com/exception_notification/) (the exception_notification gem now), and [Honeybadger](http://honeybadger.io).  When a worker raises an error, the error and message contents will be sent to the service so that you can be notified and fix the bug.
2. **Automatic failure retry** - Sidekiq will retry processing failures with an exponential backoff using the formula `retry_count**4 + 15` (i.e. 15, 16, 31, 96, 271, ... seconds).  It will perform 25 retries over approximately 20 days.  Assuming you deploy a bug fix within that time, the message will get retried and successfully processed.  After 25 times, Sidekiq will drop the message assuming that it will never be successfully processed.
3. **Retry exhaustion** - After reaching the maximum number of retries, Sidekiq will attempt to call the 'retries_exhausted' method on your worker if your worker supports it. This gives you the opportunity to clean up or notify someone that all retries failed. 

You can disable retry support for a particular worker:

```ruby
class NonRetryableWorker
  include Sidekiq::Worker
  sidekiq_options :retry => false

  def perform(...)
  end
end
```

Alternatively, you can specify the number of retries for a particular worker:

```ruby
class LessRetryableWorker
  include Sidekiq::Worker
  sidekiq_options :retry => 5 # Only five retries and then we're outta here!

  def perform(...)
  end
end
```

After retrying enough times, Sidekiq will give up and discard the job.  Before it does that, it will call the `retries_exhausted` method on your Worker **if you've defined it**.

```ruby
class BadHire
  include Sidekiq::Worker
  
  def perform(*args)
    raise "or I don't work"
  end

  def retries_exhausted(*args)
  end
end
```

## Process Crashes

If the Sidekiq process segfaults or crashes the Ruby VM, any messages that were being processed are lost.  [Sidekiq Pro](http://sidekiq.org/pro) offers a [reliable queueing](Reliability) feature which can recover from process crashes.