Sidekiq provides a simple testing API similar to ActionMailer.  Instead of pushing jobs to Redis, it pushes them into a `jobs` array which you can access.  Require it in your {test,spec}_helper.rb:

```ruby
require 'sidekiq/testing'
```

Then in your test, you can assert that jobs were pushed to the queue:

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

To test your worker, just treat it like a ruby object.  Easy!

```ruby
work = HardWorker.new
work.perform(1, 2)
```