Sidekiq makes every effort to make usage with modern Rails applications
as simple as possible.  Please see the [ActiveJob
page](https://github.com/sidekiq/sidekiq/wiki/Active+Job) if you want to use Sidekiq with ActiveJob.

# Rails

1. Add sidekiq to your Gemfile:

  ```ruby
  gem 'sidekiq'
  ```

2. Add these two lines to `config/routes.rb`:

```ruby
require "sidekiq/web" # require the web UI

Rails.application.routes.draw do
  mount Sidekiq::Web => "/sidekiq" # access it at http://localhost:3000/sidekiq
  ...
end
```

2. Add a job in `app/sidekiq` to process jobs asynchronously:

Run this command in your shell:

```
rails generate sidekiq:job hard
```

[It generates the job file as well as the test or spec, depending on the
test framework you have configured.](https://github.com/sidekiq/sidekiq/blob/main/lib/generators/sidekiq/job_generator.rb)


  ```ruby
  class HardJob
    include Sidekiq::Job

    def perform(name, count)
      # do something
    end
  end
  ```

Your `perform` method arguments must be simple, basic types like String, integer, boolean that are supported by JSON.  Complex Ruby objects will not work.


To namespace your `hard` job in a `rock` namespace:

```
rails generate sidekiq:job rock/hard
```

This will generate the following:

```ruby
class Rock::HardJob
  include Sidekiq::Job

  def perform(*args)
    # Do something
  end
end
```

3. Create a job to be processed asynchronously:

  ```ruby
  HardJob.perform_async('bob', 5)
  ```
  Note that `perform` is an instance method, whereas `perform_async` is called on the class.

  You can also create a job to be processed in the future:

  ```ruby
  HardJob.perform_in(5.minutes, 'bob', 5)
  HardJob.perform_at(5.minutes.from_now, 'bob', 5)
  ```

**Note:** _The `5.minutes.from_now` syntax is Rails specific. If you are not using Rails, use unix epoch thus:_

```ruby
HardJob.perform_at(Time.now+5*60, 'bob', 5)
```

4. Start sidekiq from the root of your Rails application so the jobs will be processed:

  ```
  bundle exec sidekiq
  ```

That's it.

## Plain Ruby

`por.rb` in [`examples/`](https://github.com/sidekiq/sidekiq/tree/main/examples) is a "Plain Old Ruby" example.

Watch an overview:

[![Getting Started](http://img.youtube.com/vi/bfPb1zD91Rg/0.jpg)](https://www.youtube.com/watch?v=bfPb1zD91Rg&index=1&list=PLjeHh2LSCFrWGT5uVjUuFKAcrcj5kSai1 "Getting Started")

Next: [[The Basics]]
