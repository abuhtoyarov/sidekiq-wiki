Sidekiq makes every effort to make usage with modern Rails applications as simple as possible.  Please see the [ActiveJob page](https://github.com/mperham/sidekiq/wiki/Active+Job) if you want to use Sidekiq with ActiveJob.

# Rails

1. Add sidekiq to your Gemfile:

  ```ruby
  gem 'sidekiq'
  ```

2. Add a worker in `app/workers` to process jobs asynchronously:

  ```console
  rails g sidekiq:worker Hard # will create app/workers/hard_worker.rb
  ```

  ```ruby
  class HardWorker
    include Sidekiq::Worker
    def perform(name, count)
      # do something
    end
  end
  ```

3. Create a job to be processed asynchronously:

  ```ruby
  HardWorker.perform_async('bob', 5)
  ```
  Note that `perform` is an instance method, whereas `perform_async` is called on the class.

  You can also create a job to be processed in the future:

  ```ruby
  HardWorker.perform_in(5.minutes, 'bob', 5)
  HardWorker.perform_at(5.minutes.from_now, 'bob', 5)
  ```
  NOTE: If you are testing this out in Rails console and you use spring you may need to stop spring so that you can access the new worker.

4. Start sidekiq from the root of your Rails application so the jobs will be processed:

  ```
  bundle exec sidekiq
  ```

That's it. You probably should tune your Active Record pool size if your workers are using Active Record.  See [Advanced Options](Advanced-Options) for more detail.

## Plain Ruby

There are some non-Rails examples in [`examples/`](https://github.com/mperham/sidekiq/tree/master/examples). `por.rb` is a "Plain Old Ruby" example, and `sinkiq.rb` is a Sinatra integration.

Watch an overview:

[![Getting Started](http://img.youtube.com/vi/bfPb1zD91Rg/0.jpg)](https://www.youtube.com/watch?v=bfPb1zD91Rg&index=1&list=PLjeHh2LSCFrWGT5uVjUuFKAcrcj5kSai1 "Getting Started")

Next: [[The Basics]]