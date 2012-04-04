# Deployment

## Capistrano

Sidekiq integrates easily with Capistrano so that when you deploy your Rails app, Sidekiq will restart also.  You need to add [`config/sidekiq.yml`](/mperham/sidekiq/blob/master/examples/config.yml) with any custom Sidekiq configuration options and `require 'sidekiq/capistrano'` in your `config/deploy.rb` file.

## Heroku
Using sidekiq with Heroku is simple, you need to use the new Cedar stack and add a `Procfile` to your Rails app to start a sidekiq worker process:

    web: bundle exec unicorn ...
    worker: bundle exec sidekiq ...

Sidekiq will automatically configure itself to use Redis-to-Go so you don't need to customize the Redis server location.

See [this page](http://devcenter.heroku.com/articles/procfile) for more details about Procfiles, Foreman and Heroku.