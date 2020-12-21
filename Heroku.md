Using sidekiq with Heroku is simple, use `Procfile` with your Rails app to start a worker process:

    web: bundle exec puma ...
    worker: bundle exec sidekiq

See [this page](http://devcenter.heroku.com/articles/procfile) for more details about Procfiles, Foreman and Heroku.

## Redis

To connect to your Redis addon, you'll need to tell Sidekiq which environment variable name to use by setting REDIS_PROVIDER to the name of that variable, e.g. `heroku config:set REDIS_PROVIDER=REDISTOGO_URL`. Make sure you're using [discrete Redis instances](https://github.com/mperham/sidekiq/wiki/Using-Redis#multiple-redis-instances) for any other purposes such as a [Rails cache store](http://guides.rubyonrails.org/caching_with_rails.html#activesupport-cache-rediscachestore).

## Configuration

### Memory

Setting this environment variable will greatly [reduce Sidekiq's memory usage](https://www.mikeperham.com/2018/04/25/taming-rails-memory-bloat/) and is highly recommended:

```
heroku config:set MALLOC_ARENA_MAX=2
```

### Concurrency

I don't recommend setting Sidekiq's concurrency greater than 10. At larger values, you will see poor performance due to CPU contention. With `1x` and `2x` dynos, I would set concurrency to 5.

### Environment Variables

Sidekiq will pay attention to a few well-known environment variables:

- REDIS_PROVIDER - should contain the name of the environment variable for your chosen Redis provider
- RAILS_ENV - "production", "staging", "development", alternative to `-e`
- RAILS_MAX_THREADS - controls process concurrency, alternative to `-c`

### Dyno Types

The best dyno types for Rails apps are the `2x` and `Performance-L` dynos. I don't suggest using `1x` or `Performance-M` dynos unless you have a specific reason. If you are using `Performance-L` dynos, I strongly encourage purchasing Sidekiq Enterprise as its [Multi-Process](Ent-Multi-Process) feature will dramatically improve Sidekiq's concurrency and allow it to crunch through 8x as many jobs (since each P-L dyno has 8 cores).

This is all you need to get awesome performance on a `P-L`:

```
worker: SIDEKIQ_MAXMEM_MB=1750 bundle exec sidekiqswarm ...
```

With SIDEKIQ_MAXMEM_MB, the swarm parent process will restart any Sidekiq child processes which bloat past 1.75GB of memory. Since P-Ls have 14GB of memory (8 * 1.75 = 14), this should keep the entire thing within RAM with no more R14 memory errors.

### Connection Pool Sizing

Don't. All modern connection pools in Ruby are lazy, they will use as many connections as they need but no more. Lower Sidekiq's concurrency if you need to use fewer connections.

### Shutdown Timeout

Heroku puts a hard limit of 30 seconds on a process restart, Sidekiq's default of `-t 25` gives jobs 25 seconds to finish before starting the "force shutdown" procedure. After 25 seconds, Sidekiq will push any remaining unfinished jobs back to Redis and exit.
Make sure your jobs are [idempotent](Best-Practices) so they will safely restart when the process starts back up.

You can optionally use `require 'sidekiq/api';Sidekiq::ProcessSet.new.each(&:quiet!)` in a pre-deploy hook to give your jobs even more time to finish.