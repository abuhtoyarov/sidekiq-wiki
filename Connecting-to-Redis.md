In most cases, connecting Sidekiq to Redis is straightforward.  There are several edge cases and gotchas to beware of.

# Using a Custom Redis Connection

## Server-side

The Sidekiq server is what is started when you run `bundle exec sidekiq`.  You can manually create Sidekiq's Redis connection pool if you want to completely control the Redis connection.

```ruby
Sidekiq.configure_server do |config|
  config.redis = ConnectionPool.new(:size => Sidekiq.options[:concurrency] + 2, :timeout => 1) do
    MyRedisWrapper.new(...)
  end
end
```

Ideally the pool is large enough to have a connection for every worker thread.  The server's connection pool should **never** be lower than 3.

## Client-side

The Sidekiq client runs within your Rails or Sinatra app server process and pushes jobs onto Redis.

### Forking App Server

If you are using a single-threaded, forking app server like Unicorn or Passenger, you'll need to create the ConnectionPool within the after_fork block:

config/unicorn.rb
```ruby
after_fork do
  Sidekiq.configure_client do |config|
    config.redis = ConnectionPool.new(:size => 1, :timeout => 1) do
      MyRedisWrapper.new(...)
    end
  end  
end
```

### Threaded App Server

If you are using a threaded app server like Puma or Rainbows, you can create the ConnectionPool within the sidekiq initializer like normal, making sure you create a Pool big enough to handle :

config/initializers/sidekiq.rb
```ruby
request_thread_count = Puma.cli_config.options["max_threads"]
Sidekiq.configure_client do |config|
  config.redis = ConnectionPool.new(:size => request_thread_count, :timeout => 1) do
    MyRedisWrapper.new(...)
  end
end  
```