## Server

Sidekiq uses BRPOP to pop a message off the queue in Redis.  This is very efficient and simple but it has one drawback: the message is now removed from Redis.  If Sidekiq crashes while processing that message, it is lost forever.  This is not a problem for many but some businesses need absolute reliability when processing messages.

Sidekiq Pro offers an alternative strategy for message processing using Redis' [RPOPLPUSH](http://redis.io/commands/rpoplpush) command which ensures that a crash will not result in lost messages.  To enable "reliable fetch" you must tag each process on a machine with a unique index and require the strategy:

**Start Sidekiq with a unique index for each process on the machine:**
```
sidekiq -e production -i 0
sidekiq -e production -i 1
sidekiq -e production -i 2
```

**Require the reliable fetch code:**
```ruby
Sidekiq.configure_server do |config|
  require 'sidekiq/pro/reliable_fetch'
end
```

When Sidekiq starts, you should see ReliableFetch activated:

```
INFO: Booting Sidekiq 2.6.2 with Redis at redis://localhost:6379/0
INFO: Running in ruby 1.9.3p327 (2012-11-10 revision 37606) [x86_64-darwin11.4.2]
INFO: Sidekiq Pro 0.9.0, commercially licensed.  Thanks for your support!
INFO: ReliableFetch activated
INFO: Starting processing, hit Ctrl-C to stop
```

### Heroku

On Heroku, use [$DYNO](https://devcenter.heroku.com/changelog-items/293) and some bash trickery to set the worker index:

```
# DYNO will be set to worker.1, worker.2, etc for each worker process
sidekiq -i ${DYNO:-1}
```

### Caveats

Prior to sidekiq-pro 1.3.0, a Sidekiq process with reliable queueing did not support queue weights, only strict queue priority, when pulling jobs. Sidekiq-pro >= 1.3.0 supports queue weighting using weighted random choice.

#### Strict queue ordering algorithm
```
sidekiq -e production -i 0 -q critical -q default -q bulk
```

The algorithm for fetching work from queues is as follows:

> Check Q1 without blocking
>
> Check Q2 without blocking
>
> ...
>
> Check Qn without blocking
> 
> Check Q1 with blocking, timeout of options[:fetch_timeout] or 1 second (prior to 1.3.0, the timeout was options[:timeout])
>
> Check Q2 without blocking
>
> ...
>
> Check Qn without blocking
> 
> Check Q1 with blocking, timeout of options[:fetch_timeout] or 1 second (prior to 1.3.0, the timeout was options[:timeout])
>
> Check Q2 without blocking
>
> ...
>
> Check Qn without blocking

Beware that strict prioritization can lead to starvation: `bulk` jobs will only be processed once the `critical` and `default` queues are empty.  You can switch priorities for different processes to ensure everyone gets processed:

```
sidekiq -e production -i 0 -q critical -q default -q bulk
sidekiq -e production -i 1 -q bulk -q default -q critical
```

#### Weighted queue ordering algorithm

```
sidekiq -e production -i 0 -q critical,3 -q default,1 -q bulk,2
```

When using weighted queues, sidekiq will randomly choose a queue to check, without blocking, using weighted random choice. For example, in the command given above, sidekiq will `sample` from the array `["critical", "critical", "critical", "default", "bulk", "bulk"]`

## Notes about index

The indexes specified for the queues need only be unique within the scope of the workers on a single machine that access the same queue. For example, this is a valid configuration:

Worker Machine A

```
sidekiq -e production -i 0 -q critical
sidekiq -e production -i 0 -q default
```

Worker Machine B

``` 
sidekiq -e production -i 0 -q default
sidekiq -e production -i 1 -q default
```

As long as the combination of (hostname, queue, index) is unique, you're ok.

## Client

When the Sidekiq client pushes a job to Redis, it just assumes the network call will work.  There's no error handling so any exception will trickle up into your app and cause a 500 error.  The Sidekiq Pro client offers additional reliability by locally enqueueing the job for delivery once the network connection is successfully re-established.

There are a few limitations:

* the local queue is non-persistent so if the client process is restarted, the jobs are lost.
* the local queue doesn't work with Batches so any Redis network issues when creating a batch will still cause an exception and fail.

You can activate "reliable push" in your sidekiq initializer:

```ruby
require 'sidekiq/pro/reliable_push'
```