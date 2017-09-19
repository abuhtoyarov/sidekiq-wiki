## Overview

To safely shut down Sidekiq, you need to send it the TSTP signal as **early** as possible in your deploy process and the TERM signal as **late** as possible.  TSTP tells Sidekiq to stop pulling new work and finish all current work.  TERM tells Sidekiq to exit within N seconds, where N is set by the `-t` timeout option and defaults to 8.  Using TSTP+TERM in your deploy process gives your jobs the maximum amount of time to finish before exiting.

If any jobs are still running when the timeout is up, Sidekiq **will** push those jobs back to Redis so they can be rerun later.

[![Deployment](http://img.youtube.com/vi/50nm6pY2gwg/0.jpg)](https://www.youtube.com/watch?v=50nm6pY2gwg&list=PLjeHh2LSCFrWGT5uVjUuFKAcrcj5kSai1)

## Network Architecture

I recommend running 1 or more Sidekiqs per app server in your production cluster.  At The Clymb, we run two Sidekiqs on each of our three app servers, for six total processes.  With default concurrency of 25, this gives us 150 worker threads.  All six processes talk to the same master Redis server and we use `high`, `default` and `low` queues to keep things as simple as possible.

Running separate machines for Sidekiq or using many different queues adds complexity where it is not needed for us.

## Heroku

Using sidekiq with Heroku is simple, add a `Procfile` to your Rails app to start a sidekiq worker process:

    web: bundle exec puma ...
    worker: bundle exec sidekiq -t 25 ...

To connect to your Redis addon, you'll need to tell Sidekiq which environment variable name to use.  Set
`heroku config:set REDIS_PROVIDER=REDISTOGO_URL` env variable for it to work.

Keep in mind that Heroku puts a hard limit of 30 seconds on a process restart, the `-t 25` tells Sidekiq to give the jobs 25 seconds to finish before starting the "force shutdown" procedure.  You cannot send
the TSTP signal but you can optionally use `Sidekiq::ProcessSet.new.each(&:quiet!)` in a pre-deploy hook to give your jobs even more time to finish.  After that 25 second limit, Sidekiq will push any unfinished jobs back to Redis; make sure your jobs are [idempotent](Best-Practices) so it can restart them when the process starts back up.

See [this page](http://devcenter.heroku.com/articles/procfile) for more details about Procfiles, Foreman and Heroku.

## Nanobox
To use sidekiq with [Nanobox](http://nanobox.io), add a `boxfile.yml` to your app with a `worker` component that will run a sidekiq worker process and a `data` component for the redis queue.

```yaml
run.config:
  engine: ruby

worker.sidekiq:
  start: bundle exec sidekiq

data.queue:
  image: nanobox/redis
```

Configure Sidekiq to connect to Redis using the auto-generated environment variables.

```ruby
Sidekiq.configure_client do |config|
  config.redis = { url: "redis://#{ENV['DATA_QUEUE_HOST']}:6379/5" }
end

Sidekiq.configure_server do |config|                                                                                
    config.redis = { url: "redis://#{ENV['DATA_QUEUE_HOST']}:6379/5" }                 
end
```

Similar to Heroku, you can use a [deploy hook](https://docs.nanobox.io/boxfile/deploy-config/) with a `Sidekiq::ProcessSet.new.each(&:quiet!)` Rakefile task to push any unfinished jobs back to Redis.

See [this page](https://docs.nanobox.io/boxfile/) for more details about boxfiles and Nanobox.

## Running your own Process

If you want to run Sidekiq on your own server, use Upstart or Systemd to start Sidekiq as a system service.  This will ensure the process is restarted if Sidekiq crashes.

Here's an example [Upstart config](https://github.com/mperham/sidekiq/tree/master/examples/upstart) used to manage Sidekiq instances.  These files go in `/etc/init` and will automatically startup Sidekiq when the machine is booted.  The Sidekiq process group can be very simply managed with `[start | stop | restart] workers`.

Here's an example [systemd unit file](https://github.com/mperham/sidekiq/tree/master/examples/systemd).

Sidekiq Enterprise's `sidekiqswarm` binary makes it trivial to start N Sidekiq processes with a single Upstart/Systemd service.  Take a look at [Foreman](https://github.com/ddollar/foreman) for a useful tool to automate your application processes in development and production. 

## Capistrano

Use the `capistrano-sidekiq` gem ([github](https://github.com/seuros/capistrano-sidekiq)).  Integrated support has been removed.  Warning: Capistrano uses daemonization by default so if the Sidekiq process crashes, it will not restart automatically.

## Events

Sidekiq fires process lifecycle events when starting up and shutting down:

```ruby
Sidekiq.configure_server do |config|
  # runs after your app has finished initializing but before any jobs are dispatched.
  config.on(:startup) do
    make_some_singleton
  end
  config.on(:quiet) do
    puts "Got TSTP, stopping further job processing..."
  end
  config.on(:shutdown) do
    puts "Got TERM, shutting down process..."
    stop_the_world
  end
end
```

This can be extremely useful if you want to start/stop your own threads/actors.


Previous: [[Delayed Extensions]] Next: [[Monitoring]]