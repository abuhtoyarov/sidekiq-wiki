Sidekiq is migrating from the current `redis` gem to the new [`redis-client`](https://github.com/redis-rb/redis-client) gem. None of this page applies to your application's direct usage of Redis; you can continue to use the `redis` gem however and whenever you want within your own code.

## Why?

redis-client:

* requires Redis server 6.0+
* requires Ruby 2.5+, removing legacy Ruby support
* reduces the size of the codebase by using the RESP3 protocol
* reduces API complexity

## Migrating your Code

If you use `Sidekiq.redis` to perform any Redis operations, you'll want to beta test the new gem.

NB: Unlike redis, redis-client is explicitly **not thread-safe or fork-safe**. Sidekiq uses redis connections in a safe manner but your application code might not. Check your initializers for unsafe global singletons or constants holding Redis connections. Your application can use Sidekiq's redis pool or you can create your own pool of connections.

```ruby
$redis = ::RedisClient.new # very bad
REDIS = ::RedisClient.new # very bad

POOL = ::RedisClient.config({ ... }).new_pool      # very good
POOL.call("SET", key, value)                       # very good
POOL.with {|redis| redis.call("SET", key, value) } # very good

Sidekiq.redis {|c| c.call("SADD", "myset", 1) } # good
```

## Beta Testing

Sidekiq 6.5 includes beta support for using the new gem. You must be running Redis server 6.x.

1. Add `gem 'redis-client'` to your Gemfile.
2. Add this to the top of your initializer:
```ruby
Sidekiq::RedisConnection.adapter = :redis_client
```

Any code which uses `Sidekiq.redis { |conn| ... }` will see the new client. Sidekiq supports both the old and new Redis gems by using a compatibility facade; 95% of Sidekiq's redis-related code didn't need to change. Other 3rd party Sidekiq plugins might not yet support the new gem.

## Plugins

If you maintain a Sidekiq plugin, use the steps above to enable `redis-client` in your test suite. You'll set the adapter in your test suite's helper setup.

## The Future

If all goes according to plan, Sidekiq 7.0 will remove support for the old Redis gem. Please note the code in `sidekiq/redis_connection/redis_client_adapter.rb` is an implementation detail and subject to change.