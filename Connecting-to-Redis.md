## using Sidekiq's configure blocks

By default, Sidekiq assumes Redis is located at `localhost:6379`. This is fine for development but for many production deployments you will probably need to point Sidekiq to an external Redis server. It is important to note that to configure the location of Redis, you must define *both* the `Sidekiq.configure_server` and `Sidekiq.configure_client` blocks. To do this throw the following code into `config/initializers/sidekiq.rb`.  

```ruby
Sidekiq.configure_server do |config|
  config.redis = { :url => 'redis://redis.example.com:7372/12', :namespace => 'mynamespace' }
end

Sidekiq.configure_client do |config|
  config.redis = { :url => 'redis://redis.example.com:7372/12', :namespace => 'mynamespace' }
end
```
**NOTE:** The configuration hash *must* have symbolized keys. 

**NOTE:** The `:namespace` parameter is optional, but recommended if Sidekiq is sharing access to a Redis database.

**NOTE:** Replace "7372" with the port you're using for Redis.

## via ENV variable

You can also set the Redis url using environment variables. 

Set the `REDIS_PROVIDER` env var to the key of the env var containing the redis server url. 
(Example with RedisGreen: set `REDIS_PROVIDER=REDISGREEN_URL` and Sidekiq will use the value of the `REDISGREEN_URL` env var when connecting to Redis.)

You may also use the generic `REDIS_URL` which may be set to your own private Redis server.

RedisToGo can be used with the default `REDISTOGO_URL` env var in Sidekiq 2.x and earlier (`REDISTOGO_URL` is supported for legacy reasons, the `REDIS_PROVIDER` and `REDIS_URL` vars are recommended).

## Complete Control

If you need complete control when creating the Redis connection, e.g. if you are using redis-failover or Redis Sentinel, you can provide Sidekiq with a pre-built connection pool:

```ruby
redis_conn = proc {
  Redis.new # do anything you want here
}
Sidekiq.configure_client do |config|
  config.redis = ConnectionPool.new(size: 5, &redis_conn)
end
Sidekiq.configure_server do |config|
  config.redis = ConnectionPool.new(size: 25, &redis_conn)
end
```
