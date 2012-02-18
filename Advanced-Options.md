sidekiq offers a few advanced options:

## Location of Redis

By default, sidekiq assumes Redis is at localhost:6379.  This is fine for development but for most deployments you'll need to point sidekiq to an external Redis server:

```
sidekiq -s redis://redis.example.com:7372/db
```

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

## Middleware

Sidekiq has a similar notion of middleware to Rack: these are small bits of code that can implement functionality.  Sidekiq breaks middleware into client-side and server-sider.  Client-side middleware runs around the pushing of the message to Redis and allows you to modify/stop the message before it gets pushed.

Sidekiq provides a "UniqueJobs" client-side middleware that checks to ensure that there is not already a duplicate message enqueued for processing in the last 30 minutes.  If it does exist, it stops the message from going to Redis.

```ruby
class Sidekiq::Middleware::Client::UniqueJobs
  HASH_KEY_EXPIRATION = 30 * 60
  def call(msg, queue)
    payload_hash = Digest::MD5.hexdigest(MultiJson.encode(msg))
    Sidekiq.redis.with_connection do |redis|
      return if redis.get(payload_hash)
      redis.setex(payload_hash, HASH_KEY_EXPIRATION, 1)
    end

    yield
  end
end
```

Server-side middleware runs 'around' message processing.  The Airbrake feature above is implemented as a simple middleware.  Writing your own middleware is easy; this is the server-side middleware which ensures that ActiveRecord connections are closed after each message is processed:

```ruby
class Sidekiq::Middleware::Server::ActiveRecord
  def call(worker, msg, queue)
    yield
  ensure
    ::ActiveRecord::Base.clear_active_connections! if defined?(::ActiveRecord)
  end
end
```

Your middleware will be called with the worker instance which will process the message along with the full Hash which represents the message to process and the name of the queue it was pulled from.

You then register your middleware as part of the chain:

```ruby
class AcmeCo::MyMiddleware
  def initialize(options=nil)
    # options == { :foo => 1, :bar => 2 }
  end
  def call(worker, msg, queue)
    yield
  end
end

Sidekiq.server_middleware do |chain|
  chain.add AcmeCo::MyMiddleware, :foo => 1, :bar => 2
end
```

I'd suggest putting this code in `config/initializers/sidekiq.rb` in your Rails app.