There are three aspects of reliability with Sidekiq and Redis: 

1. pushing jobs to Redis with the client, see the [client reliability](Pro-Reliability-Client) page.
2. fetching jobs from Redis with the server, see below.
3. scheduling jobs, see below.

## Setup

TL;DR To use the Reliability features in Sidekiq Pro, add this to your initializer:

```ruby
Sidekiq::Client.reliable_push! unless Rails.env.test?

Sidekiq.configure_server do |config|
  config.super_fetch!
  config.reliable_scheduler!
end
```

Read on for more detail.  This screencast gives a quick overview:

[![Reliability](http://img.youtube.com/vi/3HY6lcAvuhU/0.jpg)](https://www.youtube.com/watch?v=3HY6lcAvuhU&list=PLjeHh2LSCFrWGT5uVjUuFKAcrcj5kSai1 "Reliability")

## Using super_fetch

Sidekiq uses BRPOP to fetch a job from the queue in Redis.  This is very efficient and simple but it has one drawback: the job is now removed from Redis.  If Sidekiq crashes while processing that job, it is lost forever.  This is not a problem for many but some businesses need absolute reliability when processing jobs.

Sidekiq does its best to never lose jobs but it can't guarantee it; the only way to guarantee job durability is to **not remove it from Redis until it is complete**.  For instance, if Sidekiq is restarted mid-job, it will try to push the unfinished jobs back to Redis but networking issues can prevent this.

Sidekiq Pro offers an alternative fetch strategy, super_fetch, for job processing using Redis' [RPOPLPUSH](http://redis.io/commands/rpoplpush) command which keeps jobs in Redis.  To enable super_fetch:

```ruby
Sidekiq.configure_server do |config|
  # This needs to be within the configure_server block
  config.super_fetch!
end
```

When Sidekiq starts, you should see SuperFetch activated:

```
INFO: Sidekiq Pro 3.5.0, commercially licensed.  Thanks for your support!
INFO: Booting Sidekiq 5.0.0 with redis options {:url=>nil}
INFO: Starting processing, hit Ctrl-C to stop
INFO: SuperFetch activated
```

Any jobs which are not fully processed (e.g. due to a segfault or network failure) are restarted upon process restart.

### Fetch algorithms

super_fetch supports the same two queue prioritization mechanisms as Sidekiq's basic fetch: strict priority and weighted random.

#### Strict queue ordering
```
sidekiq -e production -q critical -q default -q bulk
```

Beware that strict prioritization can lead to starvation: `bulk` jobs will only be processed once the `critical` and `default` queues are empty.  You can switch priorities for different processes to ensure everyone gets processed:

```
sidekiq -e production -q critical -q default -q bulk
sidekiq -e production -q bulk -q default -q critical
```

#### Weighted random algorithm

```
sidekiq -e production -i 0 -q critical,3 -q default,2 -q bulk,1
```

When using weighted queues, sidekiq will randomly choose a queue to check, without blocking, using weighted random choice. For example, in the command given above, sidekiq will `sample` from the array `["critical", "critical", "critical", "default", "default", "bulk"]`

## Scheduler

Sidekiq's default scheduler is not atomic, it pops jobs off the scheduled queue and enqueues them with two network round trips.  Sidekiq Pro offers a reliable scheduler which uses Lua to perform the same task atomically:

```ruby
Sidekiq.configure_server do |config|
  config.reliable_scheduler!
end
```

This feature is optional but highly recommended to enable.  **It is not safe to enable if you are running Redis Cluster.**


### Notes

Older versions of Sidekiq Pro offered `reliable_fetch` and `timed_fetch`.  These algorithms are now deprecated and no longer documented.