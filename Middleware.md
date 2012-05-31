Sidekiq has a similar notion of middleware to Rack: these are small bits of code that can implement functionality.  Sidekiq breaks middleware into client-side and server-side.  Client-side middleware runs around the pushing of the message to Redis and allows you to modify/stop the message before it gets pushed.

# Examples

Sidekiq provides a "UniqueJobs" client-side middleware that checks to ensure that there is not already a duplicate message enqueued and awaiting processing in the last 30 minutes.  If it does exist, it stops the message from going to Redis.

```ruby
class Sidekiq::Middleware::Client::UniqueJobs
  HASH_KEY_EXPIRATION = 30 * 60
  def call(worker_class, msg, queue)
    payload_hash = Digest::MD5.hexdigest(MultiJson.encode(msg))
    Sidekiq.redis do |redis|
      return if redis.get(payload_hash)
      redis.setex(payload_hash, HASH_KEY_EXPIRATION, 1)
    end

    yield
  end
end
```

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

# Default Middleware

By default, Sidekiq's server middleware includes the following:

    def self.default_middleware
      Sidekiq::Middleware::Chain.new do |m|
        m.add Sidekiq::Middleware::Server::ExceptionHandler
        m.add Sidekiq::Middleware::Server::Logging
        m.add Sidekiq::Middleware::Server::RetryJobs
        m.add Sidekiq::Middleware::Server::ActiveRecord
        m.add Middleware::Server::Timeout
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

**UniqueJobs is no longer a default middleware**, so you will need to add it to the middleware chain if you intend to use it. You will need to add it to both the server and the client:

```ruby
Sidekiq.configure_server do |config|
  require 'sidekiq/middleware/server/unique_jobs'
  config.server_middleware do |chain|
    chain.add Sidekiq::Middleware::Server::UniqueJobs
  end
end

Sidekiq.configure_client do |config|
  require 'sidekiq/middleware/client/unique_jobs'
  config.client_middleware do |chain|
    chain.add Sidekiq::Middleware::Client::UniqueJobs
  end
end
```