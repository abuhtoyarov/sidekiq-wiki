Sidekiq is migrating from the current `redis` gem to the new [`redis-client`](https://github.com/redis-rb/redis-client) gem.

## Why?

redis-client:

* requires Redis server 6.0+
* requires Ruby 2.5+, removing legacy Ruby support
* reduces the size of the codebase by using the RESP3 protocol
* reduces API complexity

## Beta Testing

Sidekiq 6.5 includes beta support for using the new gem. You must be running Redis server 6.x.

1. Add `gem 'redis-client'` to your Gemfile.
2. Add this to the top of your initializer:
```ruby
Sidekiq::RedisConnection.adapter = :redis_client
```

Any code which uses `Sidekiq.redis { |conn| ... }` will see the new client. Sidekiq supports both the old and new Redis gems by using a compatibility facade; 95% of redis-related code didn't need to change. Other 3rd party Sidekiq plugins might not yet support the new gem.

## Plugins

If you maintain a Sidekiq plugin, use the steps above to enable `redis-client` in your test suite. You'll set the adapter in your test suite's helper setup.

## The Future

If all goes according to plan, Sidekiq 7.0 will remove support for the old Redis gem. Please note the code in `sidekiq/redis_connection/redis_client_connection.rb` is an implementation detail and subject to change.