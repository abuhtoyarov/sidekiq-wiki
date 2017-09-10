Sidekiq makes every effort to make usage with modern Rails applications as simple as possible.  Please see the [ActiveJob page](https://github.com/mperham/sidekiq/wiki/Active+Job) if you want to use Sidekiq with ActiveJob.

# Rails

1. Add sidekiq to your Gemfile:

  ```ruby
  gem 'sidekiq'
  ```

2. Add a worker in `app/workers` to process jobs asynchronously:

  ```bash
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
  ```

  You can also create jobs by calling the `delay` method on a class method for versions < 5.0:

  ```ruby
  User.delay.do_some_stuff(current_user.id, 20)
  ```

  For versions 5.0+, you will need to add this line to your initializer to re-enable and get the old behavior:
  (https://github.com/mperham/sidekiq/blob/master/5.0-Upgrade.md)
 
  ```ruby
  Sidekiq::Extensions.enable_delay!
  ```

4. Start sidekiq from the root of your Rails application so the jobs will be processed:

  ```
  bundle exec sidekiq
  ```

That's it.  You do not need to turn on thread-safe mode.  You probably should tune your Active Record pool size if your workers are using Active Record.  See [Advanced Options](Advanced-Options) for more detail.

## Plain Ruby

There are some non-Rails examples in [`examples/`](https://github.com/mperham/sidekiq/tree/master/examples). `por.rb` is a "Plain Old Ruby" example, and `sinkiq.rb` is a Sinatra integration.

Watch an overview:

[![Getting Started](http://img.youtube.com/vi/bfPb1zD91Rg/0.jpg)](https://www.youtube.com/watch?v=bfPb1zD91Rg&index=1&list=PLjeHh2LSCFrWGT5uVjUuFKAcrcj5kSai1 "Getting Started")

Next: [[The Basics]]