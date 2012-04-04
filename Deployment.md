# Deployment

## Capistrano

Sidekiq has a built-in recipe for Capistrano support so that Sidekiq is updated and restarted when you deploy your Rails application.  Just require `sidekiq/capistrano` in your `config/deploy.rb`.

## Heroku
Using sidekiq with Heroku is simple, you need to use the new Cedar stack and add a `Procfile` to your Rails app to start a sidekiq worker process:

    web: bundle exec unicorn ...
    worker: bundle exec sidekiq ...

Sidekiq will automatically configure itself to use Redis-to-Go so you don't need to customize the Redis server location.

See [this page](http://devcenter.heroku.com/articles/procfile) for more details about Procfiles, Foreman and Heroku.