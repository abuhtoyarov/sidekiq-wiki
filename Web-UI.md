To activate the Sidekiq Pro Web UI, you must require it instead of `sidekiq/web`:

```ruby
require 'sidekiq/pro/web'
```

## Filtering

Sidekiq's retry set is very handy to diagnose and fix bugs in your code but it can fill up with hundreds or thousands of jobs, making it difficult at times to find the jobs you want to focus on.

Sidekiq Pro allows you to filter the jobs in the Dead, Retry and Scheduled queues to see only the jobs you care about:

![filtering](https://f.cloud.github.com/assets/2911/1619465/f47529f2-5657-11e3-8cd1-33899eb72aad.png)

Type any substring that can be found in the job data: the worker class, a snippet of the arguments, etc.

**Note: you must be running Redis 2.8.  The filter box does not show at all if an earlier version is detected.**

## Sharding

Sidekiq Pro can monitor multiple Sidekiq shards in a single web process.  You must create a different connection pool for each shard and mount a different copy of the Web UI for each shard:

```ruby
POOL1 = ConnectionPool.new { Redis.new(:url => "redis://localhost:6379/0") }
POOL2 = ConnectionPool.new { Redis.new(:url => "redis://localhost:6378/0") }

mount Sidekiq::Pro::Web => '/sidekiq' # default
mount Sidekiq::Pro::Web.with(redis_pool: POOL1), at: '/sidekiq1', as: 'sidekiq1' # shard1
mount Sidekiq::Pro::Web.with(redis_pool: POOL2), at: '/sidekiq2', as: 'sidekiq2' # shard2
```