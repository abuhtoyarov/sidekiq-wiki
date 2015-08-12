Sidekiq Enterprise supports periodic jobs, aka cron or recurring jobs.  You register your periodic jobs with a schedule upon startup and Sidekiq will fire off corresponding jobs on that schedule.

## Definition

Periodic Jobs should be defined in your Sidekiq initializer, like so:

```ruby
Sidekiq.configure_server do |config|
  config.periodic do |mgr|
    # see any crontab reference for the first argument
    # e.g. http://www.adminschoice.com/crontab-quick-reference
    mgr.register('0 * * * *', SomeHourlyWorkerClass)
    mgr.register('* * * * *', SomeWorkerClass, retry: 2, queue: 'foo')
    mgr.register(cron_expression, worker_class, job_options={})
  end
end
```

For example, with the schedule above Sidekiq will create a `SomeWorkerClass` job every minute in the `foo` queue to be processed like any normal job.  If the job raises an error, Sidekiq will retry it like any normal job.  Periodic job options will override any options set with `sidekiq_options` within the Worker class.

## Web UI

The Web UI exposes a "Cron" tab with any registered jobs.  You can see an overview of all registered jobs and see job execution history.  Make sure you `require 'sidekiq-ent/web'` in your `config/routes.rb`.

![screenshot](https://github.com/mperham/sidekiq/blob/master/examples/ent-periodic.png)

## Notes

* The `perform` method for periodic workers must take **NO** parameters (or have default values for all parameters).