Sidekiq makes every effort to make usage with modern Rails applications as simple as possible.  Please see the [ActiveJob page](https://github.com/mperham/sidekiq/wiki/Active+Job) if you want to use Sidekiq with ActiveJob.

# Rails

1. Add sidekiq to your Gemfile:

  ```ruby
  gem 'sidekiq'
  ```

2. Add a worker in `app/workers` to process jobs asynchronously:

Run this command in your shell:

```
rails generate sidekiq:worker hard
```

[It generates the worker file as well as the test or spec, depending on the test framework you have configured.](https://github.com/mperham/sidekiq/blob/master/lib/generators/sidekiq/worker_generator.rb)


  ```ruby
  class HardWorker
    include Sidekiq::Worker

    def perform(name, count)
      # do something
    end
  end
  ```

Your `perform` method arguments must be simple, basic types like String, integer, boolean that are supported by JSON.  Complex Ruby objects will not work.


To namespace your `hard` worker in a `rock` namespace:

```
rails generate sidekiq:worker rock/hard
```

This will generate the following:

```ruby
class Rock::HardWorker
  include Sidekiq::Worker

  def perform(*args)
    # Do something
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

**Note:** _The `5.minutes.from_now` syntax is Rails specific. If you are not using Rails, use unix epoch thus:_

```ruby
HardWorker.perform_at(Time.now+5*60, 'bob', 5)
```

4. Start sidekiq from the root of your Rails application so the jobs will be processed:

  ```
  bundle exec sidekiq
  ```

That's it.

## Plain Ruby

`por.rb` in [`examples/`](https://github.com/mperham/sidekiq/tree/master/examples) is a "Plain Old Ruby" example.

Watch an overview:

[![Getting Started](http://img.youtube.com/vi/bfPb1zD91Rg/0.jpg)](https://www.youtube.com/watch?v=bfPb1zD91Rg&index=1&list=PLjeHh2LSCFrWGT5uVjUuFKAcrcj5kSai1 "Getting Started")

Next: [[The Basics]]