Sidekiq has a similar notion of middleware to Rack: these are small bits of code that can implement functionality.  Sidekiq breaks middleware into client-side and server-side.  Client-side middleware runs around the pushing of the message to Redis and allows you to modify/stop the message before it gets pushed.

Server-side middleware runs 'around' message processing.  The error notification feature is implemented as a simple middleware.  Writing your own middleware is easy; this is the server-side middleware which ensures that ActiveRecord connections are closed after each message is processed:

```ruby
class Sidekiq::Middleware::Server::ActiveRecord
  def call(worker, msg, queue)
    yield
  ensure
    ::ActiveRecord::Base.clear_active_connections! if defined?(::ActiveRecord)
  end
end
```

Your middleware will be called with the worker instance which will process the message along with the full Hash which represents the message to process and the name of the queue it was pulled from.

You then register your middleware as part of the chain:

```ruby
class AcmeCo::MyMiddleware
  def initialize(options=nil)
    # options == { :foo => 1, :bar => 2 }
  end
  def call(worker, msg, queue)
    yield
  end
end

Sidekiq.configure_server do |config|
  config.server_middleware do |chain|
    chain.add AcmeCo::MyMiddleware, :foo => 1, :bar => 2
  end
end
```

I'd suggest putting this code in `config/initializers/sidekiq.rb` in your Rails app.

**Remember that the workers running in the Sidekiq server can themselves push new jobs to Sidekiq, thus acting as clients.**  You must configure your client middleware within the `configure_server` block **also** in that case:

```ruby
Sidekiq.configure_client do |config|
  config.client_middleware do |chain|
    chain.add AcmeCo::MyClientMiddleware
  end
end
Sidekiq.configure_server do |config|
  config.client_middleware do |chain|
    chain.add AcmeCo::MyClientMiddleware
  end
  config.server_middleware do |chain|
    chain.add AcmeCo::MyMiddleware, :foo => 1, :bar => 2
  end
end
```

# Default Middleware

By default, Sidekiq's server middleware includes the following:

    def self.default_middleware
      Sidekiq::Middleware::Chain.new do |m|
        m.add Sidekiq::ExceptionHandler
        m.add Sidekiq::Middleware::Server::Logging
        m.add Sidekiq::Middleware::Server::RetryJobs
        m.add Sidekiq::Middleware::Server::ActiveRecord
        m.add Sidekiq::Middleware::Server::Timeout
      end
    end

* **ExceptionHandler** - integrates with Airbrake and other popular exception notification services so you are notified if your workers raise an exception.
* **Logging** - logs the start and finish of message processing
* **RetryJobs** - puts the message in the retry queue if it raises an exception
* **ActiveRecord** - closes active connections associated with the worker thread
* **Timeout** - force timeout job execution after N seconds 

If you need to remove a middleware for some reason, you can do this in your configuration:

```ruby
Sidekiq.configure_server do |config|
  config.server_middleware do |chain|
    chain.remove Sidekiq::Middleware::Server::RetryJobs
  end
end
```

# Additional Middleware

Additional middleware are provided as separated gem, see [sidekiq-middleware](https://github.com/krasnoukhov/sidekiq-middleware) for more details.