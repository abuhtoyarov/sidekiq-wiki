# Frequently Asked Questions

## How does sidekiq compare to resque or delayed_job?

Essentially all three perform the same task, asynchronous message processing, but go about it differently:

1. delayed_job uses your SQL database for storage and processes messages in a single-threaded process.  It's simple to set up but the performance and scalability aren't great.  I would not use delayed_job for systems processing 100,000s of messages/day.
1. resque uses redis for storage and processes messages in a single-threaded process.  The redis requirement makes it a little more difficult to set up, compared to delayed_job, but redis is far better as a queue than a SQL database.  Being single-threaded means that processing 20 messages in parallel requires 20 processes, which can take a lot of memory.
1. sidekiq uses redis for storage and processes messages in a multi-threaded process.  It's just as easy to set up as resque but more efficient in terms of raw processing speed.  Your worker code does need to be thread-safe.

## What kind of performance can I expect to see with sidekiq?

Performance is too variable to give a simple answer.  Most server-side work is dominated by I/O time and Sidekiq shines when lots of I/O is present.  You should see an order of magnitude improvement or more with one Sidekiq process vs one Resque or Delayed::Job process.

## How does Sidekiq compare to girl_friday?

girl_friday uses the same underlying design as Sidekiq, threads and actors, but girl_friday is designed to run as a set of threads inside your Rails process.  Sidekiq is a more traditional message processor; it runs as a separate long-running process, independent from your Rails process.

## How can I schedule jobs to run in the future?

Sidekiq 2.0 added scheduled jobs. See [Scheduled Jobs](Scheduled-Jobs).

## Why Sidekiq over Multi-threaded Resque?

Back at Carbon Five I worked on [improving Resque to use threads instead of forking](http://blog.carbonfive.com/2011/09/16/improving-resques-memory-efficiency/). That project was the basis for Sidekiq. I would suggest using Sidekiq over that fork of Resque for a few reasons:

* MT Resque was a one-off for a Carbon Five client and is not supported.  There are a number of bugs that were not solved, e.g. the web UI's display of worker threads, because they were not important to the client.
* Sidekiq was built from the ground up to use threads via Celluloid.
* Sidekiq has [middleware](/mperham/sidekiq/wiki/Middleware), which lets you do cool things in the job lifespan. Resque doesn't support middleware like this natively.

In short, MT Resque: a quick hack to save one client a lot of money, Sidekiq: the well designed solution for the same problem.

## Wouldn't it be awesome if Sidekiq supported {MongoDB, postgresql, mysql, ...} for persistence?

Not really.  Redis provides me with an efficient set of data structures to build functionality on top of.  I'd need to abstract those structures to an API, write adapters for each system, test on various versions and then document functional and performance limitations of each system.  Just so some small percentage of my user base can avoid Redis.  Sidekiq uses **all** of the data structures Redis provides: lists, sorted sets, hashes.

If you want a queueing system that uses X, use a queuing system that uses X!  Sidekiq's mantra is **simple and efficient**.  Redis is both.  Abstracting data storage is neither.

## Why am I seeing a lot of "Can't find ModelName with ID=12345" errors with Sidekiq?

Your client is creating the Model instance within a transaction and pushing a job to Sidekiq.  Sidekiq is trying to execute your job before the transaction has actually committed.  Use Rails's `after_commit :on => :create` hook or move the job creation outside of the transaction block.

## How can I process a certain queue in serial?

You can't, by design.  Sidekiq is designed for asynchronous processing of jobs that can be completed in isolation and independent of each other.  Jobs will be popped off of Redis in the order in which they were pushed but there's no guarantee that Job #1 will execute fully before Job #2 is started.

If you need serial execution, you should look into other systems which give those types of guarantees.

Note you can create a Sidekiq process dedicated to processing a queue with a single worker.  This will give you serial execution but it's a hack.

## Why doesn't Sidekiq autoload my Rails application code?

Rails has two features which are relevant here: eager loading and autoloading.  Autoloading is only active in development mode and is **not** thread-safe so Sidekiq disables it and uses eager loading only.  Eager loading loads your code only once when starting the server - it does not reload your code between jobs.  If you have code located outside of the standard Rails directories (e.g. app/models, app/controllers, etc), Sidekiq will not see it unless you add the path to `eager_load_paths` in your Rails application configuration:

```ruby
# in config/application.rb
module AcmeCorp
  class Application < Rails::Application
    config.eager_load_paths += ["#{config.root}/app/frobbers"]
  end
end
```

## Does sidekiq work on jruby?
[Yes.](https://github.com/mperham/sidekiq/issues/513)