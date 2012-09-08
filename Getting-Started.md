Sidekiq makes every effort to make usage with Rails 3 applications as simple as possible.  sidekiq does not support Rails 2.x.

## Rails 3.x

1) Add sidekiq to your Gemfile:

```ruby
gem 'sidekiq'
```

2) Add a worker in `app/workers` to process messages asynchronously:

```ruby
class HardWorker
  include Sidekiq::Worker
  def perform(name, count)
    # do something
  end
end
```

3) Send a message to be processed asynchronously:

```ruby
HardWorker.perform_async('bob', 5)
```

You can also send messages by calling the `delayed` method on an instance variable or class method:

```ruby
# instance variable
@user.delayed.do_some_stuff(20)

# or class method
or User.delayed.do_some_stuff(@user.id, 20)
```

4) Start sidekiq from the root of your Rails application so the message will be processed:

```
sidekiq
```

That's it.  You do not need to turn on thread-safe mode.  You probably should tune your ActiveRecord pool size if your workers are using ActiveRecord.  See [Advanced Options](Advanced-Options) for more detail.

## Plain Ruby

There are some non-Rails examples in `examples/`. `por.rb` is a "Plain Old Ruby" example, and `sinkiq.rb` is a Sinatra integration.