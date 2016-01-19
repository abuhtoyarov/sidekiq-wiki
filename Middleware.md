Sidekiq has a similar notion of middleware to Rack: these are small bits of code that can implement functionality.  Sidekiq breaks middleware into client-side and server-side.

* **Server-side middleware** runs 'around' job processing.  [Sidekiq's retry feature is implemented as a simple middleware](https://github.com/mperham/sidekiq/blob/master/lib/sidekiq/middleware/server/retry_jobs.rb).
* **Client-side middleware** runs before the pushing of the job to Redis and allows you to modify/stop the job before it gets pushed.

## Writing your own middleware

### Server-side middleware

Here is [the server-side middleware built into Sidekiq](https://github.com/mperham/sidekiq/blob/master/lib/sidekiq/middleware/server/active_record.rb) which ensures that ActiveRecord connections are closed after each job is processed:

```ruby
class Sidekiq::Middleware::Server::ActiveRecord
  def call(worker, job, queue)
    yield
  ensure
    ::ActiveRecord::Base.clear_active_connections! if defined?(::ActiveRecord)
  end
end
```

Your middleware will be called with the worker instance which will process the job along with the full Hash which represents the job to process and the name of the queue it was pulled from.

```ruby
class AcmeCo::MyMiddleware
  def initialize(options=nil)
    # options == { :foo => 1, :bar => 2 }
  end
  def call(worker, msg, queue)
    yield
  end
end
```

You then register your middleware as part of the chain:

```ruby
Sidekiq.configure_server do |config|
  config.server_middleware do |chain|
    chain.add AcmeCo::MyMiddleware, :foo => 1, :bar => 2
  end
end
```

I'd suggest putting this code in `config/initializers/sidekiq.rb` in your Rails app.


### Client-side middleware

Here is an example of some client-side middleware. Client middleware may receive the class argument as a Class object *or* a String containing the name of the class.  You can use client-side middleware to add job metadata to the job before pushing it to Redis.  The same job data will be available to the server-side middleware before the job is executed, if you need to set up some global state, e.g. current locale, current tenant in a multi-tentant app, etc.

```ruby
class AcmeCo::MyClientMiddleware
  def call(worker_class, job, queue, redis_pool)
    # return false/nil to stop the job from going to redis
    return false if queue != 'default'
    job['customer'] = Customer.current_id
    yield
  end
end

Sidekiq.configure_client do |config|
  config.client_middleware do |chain|
    chain.add AcmeCo::MyClientMiddleware
  end
end
```

#### Sometimes client-side middleware should be registered in both places

The jobs running in the Sidekiq server can themselves push new jobs to Sidekiq, thus acting as clients. You must configure your client middleware within the `configure_server` block **also** in that case:

```ruby
# you'll need the same Sidekiq.configure_client block as in the definition above, and...

Sidekiq.configure_server do |config|
  config.client_middleware do |chain|
    chain.add AcmeCo::MyClientMiddleware
  end
  config.server_middleware do |chain|
    chain.add AcmeCo::MyMiddleware, :foo => 1, :bar => 2
  end
end
```

## Default Middleware

By default, Sidekiq's server middleware includes the following:

```ruby
def self.default_middleware
  Sidekiq::Middleware::Chain.new do |m|
    m.add Sidekiq::Middleware::Server::Logging
    m.add Sidekiq::Middleware::Server::RetryJobs
    m.add Sidekiq::Middleware::Server::ActiveRecord
  end
end
```

* **Logging** - logs the start and finish of job processing
* **RetryJobs** - puts the job in the retry queue if it raises an exception
* **ActiveRecord** - closes active connections associated with the worker thread

If you need to remove a middleware for some reason, you can do this in your configuration:

```ruby
Sidekiq.configure_server do |config|
  config.server_middleware do |chain|
    chain.remove Sidekiq::Middleware::Server::RetryJobs
  end
end
```

Previous: [[API]] Next: [[Resque Compatibility]]