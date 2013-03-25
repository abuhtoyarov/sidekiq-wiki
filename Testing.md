Sidekiq provides a few options for testing your workers.

### Testing Worker Queueing

Similar to the `ActionMailer` testing API, instead of pushing jobs to Redis, Sidekiq pushes them into a `jobs` array which you can access. Require the `sidekiq/testing` file in your `{test,spec}_helper.rb`:

```ruby
require 'sidekiq/testing'
```

Then assert that jobs were pushed on to the queue:

```ruby
expect {
  HardWorker.perform_async(1, 2)
}.to change(HardWorker.jobs, :size).by(1)
```

```ruby
assert_equal 0, HardWorker.jobs.size
HardWorker.perform_async(1, 2)
assert_equal 1, HardWorker.jobs.size
```

You can execute all queued jobs by draining the queue:

```ruby
HardWorker.perform_async(1, 2)
HardWorker.perform_async(2, 3)
assert_equal 2, HardWorker.jobs.size
HardWorker.drain
assert_equal 0, HardWorker.jobs.size
```

If you would like to remove jobs from the queue without actually performing them:

```ruby
HardWorker.perform_async(1, 2)
HardWorker.jobs.clear
assert_equal 0, HardWorker.jobs.size
```

### Testing Workers Directly

To test your worker directly, just treat it like a ruby object. Easy!

```ruby
work = HardWorker.new
work.perform(1, 2)
```

### Testing Workers Inline

You can run Sidekiq workers inline in your tests by requiring the `sidekiq/testing/inline`file in your `{test,spec}_helper.rb`:

```ruby
require 'sidekiq/testing/inline'
```

Jobs will then be executed immediately when they are placed on the queue.  **Inline testing is mutually exclusive with `sidekiq/testing`.**  Your test suite should use one or the other.

### Testing ActionMailer delay and delay_for methods

You can access jobs by Sidekiq::Extensions::DelayedMailer

```ruby
assert_equal 0, Sidekiq::Extensions::DelayedMailer.jobs.size
MyMailer.delay.send_welcome_email('foo@example.com')
assert_equal 1, Sidekiq::Extensions::DelayedMailer.jobs.size
```

### Custom RSpec Matchers

Here are [some RSpec matchers](https://github.com/subelsky/subelsky_power_tools/blob/master/lib/subelsky_power_tools/sidekiq_assertions.rb) you can use to streamline rspec tests:

```ruby
MyWorker.should have_queued_job(2)
Collector.should have_queued_job_at(Time.new(2012,1,23,14,00),2)
```

There is also [rspec-sidekiq](https://github.com/philostler/rspec-sidekiq) which contains a collection of matchers for testing job queues and attributes
```ruby
expect(AwesomeJob).to be_processed_in :download
expect(AwesomeJob).to be_retryable true
expect(AwesomeJob).to be_retryable 5
expect(AwesomeJob).to be_unique
expect(AwesomeJob).to have_enqueued_job("Awesome", true)
expect(AwesomeJob).to have_enqueued_jobs(1) # same as expect(AwesomeJob).to have(1).jobs
```