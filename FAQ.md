# Frequently Asked Questions

## How does sidekiq compare to resque or delayed_job?

Essentially all three perform the same task, executing background jobs, but go about it differently:

1. **Delayed Job** uses your SQL database for storage and processes jobs in a single-threaded process.  It's simple to set up but the performance and scalability aren't great.  I would not use delayed_job for systems processing 100,000s of jobs/day.
1. **Resque** uses Redis for storage and processes messages in a single-threaded process.  The redis requirement makes it a little more difficult to set up, compared to delayed_job, but redis is far better as a queue than a SQL database.  Being single-threaded means that processing 20 jobs in parallel requires 20 processes, which can take a lot of memory.
1. **Sidekiq** uses redis for storage and processes jobs in a multi-threaded process.  It's just as easy to set up as resque but more efficient in terms of raw processing speed.  Your worker code does need to be thread-safe.

## What kind of performance can I expect to see with sidekiq?

Performance is too variable to give a simple answer.  Most server-side work is dominated by I/O time and Sidekiq shines when lots of I/O is present.  You should see an order of magnitude improvement or more with one Sidekiq process vs one Resque or Delayed::Job process.

The largest customers I'm aware of are processing ~500,000 jobs/min with Sidekiq with one customer reporting a peak of ~50,000 jobs/sec.  Note that on dedicated hardware, Redis should be able to handle about 7000-8000 jobs/sec.  After that, you'll need to shard your application to use multiple Redis instances or use multiple independent applications.

## Wouldn't it be awesome if Sidekiq supported {MongoDB, postgresql, mysql, SQS, ...} for persistence?

Not really.  Redis provides me with an efficient set of data structures to build functionality on top of.  I'd need to abstract those structures to an API, write adapters for each system, test on various versions and then document functional and performance limitations of each system.  Just so some small percentage of my user base can avoid Redis.  Sidekiq uses **all** of the data structures Redis provides: lists, sorted sets, hashes.

If you want a queueing system that uses X, use a queuing system that uses X!  Sidekiq's mantra is **simple and efficient**.  Redis is both.  Abstracting data storage is neither.

## Why am I seeing a lot of "Can't find ModelName with ID=12345" errors with Sidekiq?

Your client is creating the Model instance within a transaction and pushing a job to Sidekiq.  Sidekiq is trying to execute your job before the transaction has actually committed.  Use Rails's `after_commit :on => :create` hook or move the job creation outside of the transaction block.

## How can I process a certain queue in serial?

You can't, by design.  Sidekiq is designed for asynchronous processing of jobs that can be completed in isolation and independent of each other.  Jobs will be popped off of Redis in the order in which they were pushed but there's no guarantee that Job #1 will execute fully before Job #2 is started.

If you need serial execution, you should look into other systems which give those types of guarantees.

Note you can create a Sidekiq process dedicated to processing a queue with a single worker.  This will give you serial execution but it's a hack.

Also note you can use third-party extensions for sidekiq to achieve that goal.

## Why doesn't Sidekiq autoload my Rails application code?

Rails has two features which are relevant here: eager loading and autoloading.  Autoloading is only active in development mode and is **not** thread-safe so Sidekiq disables it and uses eager loading only.  Eager loading loads your code only once when starting the server - it does not reload your code between jobs.  If you have code located outside of the standard Rails directories (e.g. app/models, app/controllers, etc), Sidekiq will not see it unless you add the path to `eager_load_paths` in your Rails application configuration:

```ruby
# in config/application.rb
module AcmeCorp
  class Application < Rails::Application
    config.eager_load_paths += ["#{config.root}/lib/workers"]
  end
end
```

## Why don't CSS/JS/IMG assets load properly when I go to Sidekiq's Web UI?

### Issue with Static Asset Serving

This is **always** a web server configuration issue.  Your web server config probably has special rules for serving those static assets which don't forward the request to Rails if the asset does not exist on the filesystem, causing a 404 response instead.  For example:

```
location ~ /assets/  {
  try_files $uri;
}
```

This will search the filesystem for any uri that matches `/assets/`, which is fine for your Rails assets like `/assets/application.css` that live in `{Rails.root}/public/assets` but it also matches requests for Sidekiq's assets `/sidekiq/assets/`.  Since Sidekiq's assets live in the .gem file, a filesystem check will fail and return a 404.  The fix is simple:

```
location ~ ^/assets/  {
  try_files $uri;
}
```

Use `^` to limit the scope of the match to top-level assets only.

### Issue with X-SendFile

Rack uses the X-SendFile header to serve Sidekiq's web UI assets out of the gem.  Since your gem installation is typically located outside of your deployed project root and some web servers do not serve files outside of the project root by default for security reasons, you may need to tweak your web server configuration.

For example, in Apache you would need something like the following:

```
XSendFile on
XSendFilePath /mnt/my_project-production/shared/bundle/jruby/1.9/gems/sidekiq-2.5.3/web/assets/javascripts/vendor/
```

NB: the asset paths will change with each gem upgrade, so you'll need to remember to update your server configuration whenever you update your Sidekiq installation or use a tool that can automate the process for you.

### X-SendFile on Heroku

If you are having issues with CSS/Images loading on the Sidekiq Web UI and you deploy your app to Heroku you will need to update the following in your production.rb environment config file.

```
config.action_dispatch.x_sendfile_header = 'X-Accel-Redirect'
```
Heroku uses Nginx to server up static assets so it needs this specific x_sendfile_header to serve the Sidekiq assets correctly.

## How do I push a job to Sidekiq without Ruby?

If you are integrating two different systems, you might want to kick off a job without the benefit of the Sidekiq::Client API.  The Sidekiq message format is quite simple and stable: it's just a Hash in JSON format.  Here's the bare bones way to do it in Ruby; you can translate to the language of your choice.  Remember to adjust or remove the namespace as necessary. A unique identifier must be generated and provided for the job id.

```ruby
require 'securerandom'
redis = Redis.new(:url => 'redis://hostname:port/db')
msg = {
        "class" => 'ActiveJob::QueueAdapters::SidekiqAdapter::JobWrapper',
        "wrapped" => 'MyWorker',
        "queue" => 'namespace:queue:default',
        "args" => [{
          'job_class' => 'MyWorker',
          'job_id' => SecureRandom.hex(),
          'queue_name' => 'namespace:queue:default',
          'arguments' => [1, 2, 3],
          'locale'=>'en'}], 
        'retry' => true,
        'jid' => SecureRandom.hex(12),
        'created_at' => Time.now.to_f,
        'enqueued_at' => Time.now.to_f }
redis.lpush("namespace:queue:default", JSON.dump(msg))
```

To get the queue to show up under the "Queues" tab and the "Enqueued" count to be correct, you must also add the queue name to the `queues` set:

```ruby
redis.sadd("namespace:queues", "default")
```

## How can I tell when a job has finished?

You have two options:

1. Use a 3rd-party plugin to track the status of a given job; see the [[Related Projects]] page. If you want to surface the status of a job in your app's UI, have your page poll the server every few seconds, and then leverage the functionality of one of these plugins to send the status back via JSON.
 
2. [Sidekiq Pro](http://sidekiq.org/pro)'s [[Batches]] feature can fire a callback in your code when one or more jobs has completed.

## What happens to long-running jobs when Sidekiq restarts?

By default, Sidekiq gives workers 8 seconds to shut down.  This is carefully chosen because Heroku gives a process 10 seconds to shutdown before killing it.  After 8 seconds, any remaining jobs still in progress are pushed back onto Redis so they can be immediately restarted when Sidekiq starts back up.  Remember that Sidekiq will run your jobs AT LEAST once so they need to be [idempotent](Best-Practices).  This is one example of how a job can be run twice.

## How do I ensure a job processes on a given machine?

Example: you have job which processes a large uploaded file on the filesystem but you have Sidekiq running on several machines.  How do you ensure that a file uploaded to "app-1.example.com" is processed by a Sidekiq on "app-1.example.com"?

Easy, use hostname-specific queues.  Start up Sidekiq with ``-q `hostname` -q default`` so Sidekiq will listen to a queue for the current hostname.  

Alternatively tell each Sidekiq process to listen to a queue named after the machine’s hostname. In your `config/sidekiq.yml`, do this:

```
---
:verbose: false
:concurrency: 25
:queues:
  - <%= `hostname`.strip %>
```
Sidekiq runs the YAML file through ERB automatically so you can easily add the queue dynamically.

In your worker, configure jobs to go to the hostname-specific queue: `sidekiq_options :queue => Socket.gethostname`.  Just make sure that `hostname` returns the same value as `Socket.gethostname`.

## How can I get Sidekiq workers to reload automatically when I change the source code?

It's super easy with the [rerun](https://github.com/alexch/rerun) gem:

```
bundle exec rerun --background --dir app,db,lib --pattern '{**/*.rb}' -- bundle exec sidekiq --verbose
```

## How do I cancel a Sidekiq job?

Sidekiq does not provide this functionality; it's safer and better for the application to do it.  You should implement something like this:

``` ruby
class MyWorker
  include Sidekiq::Worker

  def perform(args)
    return if cancelled?
    # do stuff
  end

  def cancelled?
    Sidekiq.redis {|c| c.exists("cancelled-#{jid}") }
  end

  def self.cancel!(jid)
    Sidekiq.redis {|c| c.setex("cancelled-#{jid}", 86400, 1) }
  end
end
```

## How do I safely rename a Worker?

If you have jobs in Redis it is **not safe** to rename a Worker since the name is serialized into the job payload.  Here's *one weird trick they don't want you to know* to rename Workers safely:

```ruby
class MyNewWorker
  ...
end
# XXX Delete this alias in a few weeks when old jobs are safely gone
MyOldWorker = MyNewWorker
```

It's that easy!

Previous: [[Signals]] Next: [[Testing]]