Sidekiq makes every effort to make usage with modern Rails (3.0+) applications as simple as possible.

## Rails version `4.2` and later

1. Add sidekiq to your Gemfile:

  ```ruby
  gem 'sidekiq'
  ```

2. Add sidekiq as your [ActiveJob](http://edgeguides.rubyonrails.org/active_job_basics.html) adapter

  ```ruby
  # config/initializers/active_job.rb 
  if Rails.env.test?
    ActiveJob::Base.queue_adapter = :inline
  else
    ActiveJob::Base.queue_adapter = :sidekiq
  end
  ```

3. create a job file in `app/jobs/hard_job.rb`

  ```ruby
  class HardJob < ActiveJob::Base
    # Set the Queue as Default
    queue_as :default

    def perform(name)
      # do something
    end
  end
  ```

4. Trigger a job:

  ```ruby
  # perform asynchronously using Sidekiq
  HardJob.perform_later("Tomas")

  # perform without Sidekiq
  HardJob.perform_now("Tomas")
  ```

## Rails before version `4.2`

1. Add sidekiq to your Gemfile:

  ```ruby
  gem 'sidekiq'
  ```

2. Add a worker in `app/workers` to process jobs asynchronously:

  ```ruby
  class HardWorker
    include Sidekiq::Worker
    def perform(name, count)
      # do something
    end
  end
  ```

4. Create a job to be processed asynchronously:

  ```ruby
  HardWorker.perform_async('bob', 5)
  ```
  Note that `perform` is an instance method, whereas `perform_async` is called on the class.

  You can also create a job to be processed in the future:

  ```ruby
  HardWorker.perform_in(5.minutes, 'bob', 5)
  ```

  You can also create jobs by calling the `delay` method on a class method:

  ```ruby
  User.delay.do_some_stuff(current_user.id, 20)
  ```

5. Start sidekiq from the root of your Rails application so the jobs will be processed:

  ```
  bundle exec sidekiq
  ```

That's it.  You do not need to turn on thread-safe mode.  You probably should tune your Active Record pool size if your workers are using Active Record.  See [Advanced Options](Advanced-Options) for more detail.

## Plain Ruby

There are some non-Rails examples in [`examples/`](https://github.com/mperham/sidekiq/tree/master/examples). `por.rb` is a "Plain Old Ruby" example, and `sinkiq.rb` is a Sinatra integration.

Watch an overview:

[![Getting Started](http://img.youtube.com/vi/bfPb1zD91Rg/0.jpg)](https://www.youtube.com/watch?v=bfPb1zD91Rg&index=1&list=PLjeHh2LSCFrWGT5uVjUuFKAcrcj5kSai1 "Getting Started")

Next: [[The Basics]]