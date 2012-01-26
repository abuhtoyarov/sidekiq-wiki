sidekiq offers a few advanced options:

## Location of Redis

By default, sidekiq assumes Redis is at localhost:3679.  This is fine for development but for most deployments you'll need to point sidekiq to an external Redis server:

    sidekiq -s redis://redis.example.com:7372/db

## Queues

By default, sidekiq uses a single queue called "queue:default" in Redis.  If you want to use multiple queues, you can pass them to sidekiq with an optional weight argument:

    sidekiq -q foo,1 -q bar,2

A weight of 2 means that that queue will be checked twice as often as a queue of weight 1.

You need to use the `Sidekiq::Client` API directly if you want to push messages onto custom queues:

    Sidekiq::Client.push('foo', 'class' => 'HardWorker', 'args' => ['bob', 5])

## Concurrency

You can tune the amount of concurrency in your sidekiq process.  By default, sidekiq creates 25 Processors.  If you have a lot of I/O heavy processing, why not try 100?

    sidekiq -c 100

Note that ActiveRecord has a connection pool which needs to be properly configured in `config/database.yml` to work well with heavy concurrency.  Set the `pool` setting to something close or equal to the number of Processors:

    production:
      adapter: mysql
      database: foo_production
      pool: 25

## Connection Pooling

sidekiq includes the [connection_pool gem](/mperham/connection_pool) which your Workers can use.  With a connection pool, you can share a limited number of I/O connections among a larger number of threads.  

    class HardWorker
      include Sidekiq::Worker

      REDIS_POOL = ConnectionPool.new(:size => 10, :timeout => 3) { Redis.new }
      def perform(args)
        REDIS_POOL.with_connection do |redis|
          redis.lsize(:foo)
        end
      end
    end

This ensures that even if you have lots of Processors, you'll only have 10 connections open to Redis.

## Airbrake

If you have Airbrake configured for your Rails 3 application, sidekiq will use it to send any exceptions caught during processing.  The message will also be sent as part of the context for easier debugging.