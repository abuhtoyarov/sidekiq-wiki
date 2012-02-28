sidekiq offers a few advanced options:

## Capistrano

Sidekiq integrates easily with Capistrano so that when you deploy your Rails app, Sidekiq will restart also.  You need to add [`config/sidekiq.yml`](/mperham/sidekiq/blob/master/examples/config.yml) with any custom Sidekiq configuration options and require 'sidekiq/capistrano' in your `config/deploy.rb` file.

## Location of Redis

By default, sidekiq assumes Redis is at localhost:6379.  This is fine for development but for many deployments you'll need to point sidekiq to an external Redis server and an optional namespace by throwing this in `config/initializers/sidekiq.rb`

```ruby
Sidekiq.configure_server do |config|
  config.redis = Sidekiq::RedisConnection.create(:url => 'redis://redis.example.com:7372/db', :namespace => 'mynamespace', :size => 25)
end
```

You'll need to configure the Sidekiq client to use the exact same settings:

```ruby
Sidekiq.configure_client do |config|
  config.redis = Sidekiq::RedisConnection.create(:url => 'redis://redis.example.com:7372/db', :namespace => 'mynamespace', :size => 1)
end
```

Note that the Sidekiq client runs in your single-threaded Rails process so we need to tell it to only use one connection via `:size => 1`.

## Queues

By default, sidekiq uses a single queue called "default" in Redis.  If you want to use multiple queues, you can pass them to sidekiq with an optional weight argument:

```
sidekiq -q default,1 -q critical,2
```

A weight of 2 means that queue will be checked twice as often as a queue of weight 1.

Your workers can use a custom queue just by declaring it:

```ruby
class ImportantWorker
  include Sidekiq::Worker
  queue :critical

  def perform(*important_args)
    puts "Doing critical work"
  end
end
```

## Concurrency

You can tune the amount of concurrency in your sidekiq process.  By default, sidekiq creates 25 Processors.  If you have a lot of I/O heavy processing, why not try 100?

```
sidekiq -c 100
```

Note that ActiveRecord has a connection pool which needs to be properly configured in `config/database.yml` to work well with heavy concurrency.  Set the `pool` setting to something close or equal to the number of Processors:

```yml
production:
  adapter: mysql2
  database: foo_production
  pool: 25
```

## Connection Pooling

sidekiq includes the [connection_pool gem](/mperham/connection_pool) which your Workers can use.  With a connection pool, you can share a limited number of I/O connections among a larger number of threads.  

```ruby
class HardWorker
  include Sidekiq::Worker

  REDIS_POOL = ConnectionPool.new(:size => 10, :timeout => 3) { Redis.new }
  def perform(args)
    REDIS_POOL.with_connection do |redis|
      redis.lsize(:foo)
    end
  end
end
```

This ensures that even if you have lots of Processors, you'll only have 10 connections open to Redis.

## Airbrake

If you have Airbrake configured for your Rails 3 application, sidekiq will use it to send any exceptions caught during processing.  The message will also be sent as part of the context for easier debugging.