# Deployment

## Capistrano

Sidekiq integrates easily with Capistrano so that when you deploy your Rails app, Sidekiq will restart also.  Add `require 'sidekiq/capistrano'` to your `config/deploy.rb` file and if you have custom Sidekiq configuration options put them in [`config/sidekiq.yml`](/mperham/sidekiq/blob/master/examples/config.yml).

If your deployment scenario uses `capistrano/ext/multistage` for multi-tenants setup, it is a good practice to isolate Redis processes by namespacing with option `:namespace` in [`config/sidekiq.yml`](/mperham/sidekiq/blob/master/examples/config.yml).

    :namespace: sidekiq_<%= stage %>

By default, one Sidekiq process will be started on each app server.  I prefer this because it spreads out the workload and avoids machine specialization.  If you want to limit Sidekiq to a set of machines, you can define a custom Capistrano role and tell the Sidekiq recipe to use it:

    set :sidekiq_role, :sidekiq
    role :sidekiq, 'worker-1.acmecorp.com', 'worker-2.acmecorp.com'

### Configuration options

Sidekiq's Capistrano integration can be configured with these configuration options:

```ruby
set :sidekiq_cmd, "#{bundle_cmd} exec sidekiq"
set :sidekiqctl_cmd, "#{bundle_cmd} exec sidekiqctl"
set :sidekiq_timeout, 10
set :sidekiq_role, :app
set :sidekiq_pid, "#{current_path}/tmp/pids/sidekiq.pid"
set :sidekiq_processes, 1
````

## Heroku
Using sidekiq with Heroku is simple, you need to use the (default) Cedar stack and add a `Procfile` to your Rails app to start a sidekiq worker process:

    web: bundle exec unicorn ...
    worker: bundle exec sidekiq ...

Sidekiq will automatically configure itself to use Redis-to-Go so you don't need to customize the Redis server location.

See [this page](http://devcenter.heroku.com/articles/procfile) for more details about Procfiles, Foreman and Heroku.