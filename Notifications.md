Sidekiq can optionally send notifications when a Batch is complete.  **A batch is complete when all of its jobs have executed once.**  If a batch has five jobs and four finish successfully and one raises an error, that batch is considered complete, even though that one job might be retried for the next few days.

```ruby
batch = Sidekiq::Batch.new
batch.notify(:campfire)
batch.notify(:email, :to => 'bob@example.org')
batch.notify(:webhook, :url => 'https://acmecorp.com/batch/done')
batch.jobs do
  # you can mix and match workers as necessary
  10.times do |idx|
    IndexWorker.perform_async(idx)
  end
  SomeClass.delay.some_method
end
```

This will ping Campfire, send an email to bob@example.org and POST a JSON payload to a URL when a batch is complete.

# Configuration

Global notification configuration can be done in an initializer:

```ruby
Sidekiq.configure_server do |config|
  config.options[:web] = 'https://example.org/sidekiq' # optional location of Sidekiq-Web for linking to batch status
  config.options[:notifications][:campfire] = { 
    :subdomain => 'acmecorp', 
    :roomid => 111111,
    :token => '417',
  }
  config.options[:notifications][:hipchat] = { 
    :roomid => 111111,
    :token => '0a01238109238102380123',
  }
  config.options[:notifications][:webhook] = { 
    :url => 'https://default/url', 
    :username => 'mike', # optional, for Basic Auth support
    :password => 'xyzzy',
  }
  config.options[:notifications][:email] = { 
    :to => 'you@example.com',
    :via => :smtp,
    :via_options => {
      :address        => 'smtp.yourserver.com',
      :port           => '25',
      :user_name      => 'user',
      :password       => 'password',
      :authentication => :plain, # :plain, :login, :cram_md5, no auth by default
      :domain         => "localhost.localdomain" # the HELO domain provided by the client to the server
    }
  }
end  
```

Sidekiq uses [Pony](https://github.com/benprew/pony) to send emails.  The options hash above is passed directly to the `Pony.mail` method so any configuration options for Pony can easily be changed.  See the Pony documentation for further details. **You must add Pony to your Gemfile manually for email notification to work.**

# Job-Specific Configuration

```ruby
batch.notify(:campfire)
batch.notify(:email, :to => 'bob@example.org')
```

If you want to override the global configuration, just pass the same options into the `Batch#notify` method.  Sidekiq will merge the options so they override any global defaults.

# Lifecycle Events

Batches have two lifecycle events you can trigger code with `batch.on(event, klass, options={})`:

1. success - when all jobs in the batch have completed **successfully**.
1. complete - when all jobs in the batch have run once, successful or not.

```ruby
class SomeClass
  def on_complete(status, options)
    puts "Uh oh, batch has failures" if status.failures != 0
  end
  def on_success(status, options)
    puts "#{options['uid']}'s batch succeeded.  Kudos!"
  end
end
batch = Sidekiq::Batch.new
batch.on(:success, SomeClass, 'uid' => current_user.id)
```

Regarding success, if a job fails continually it's possible the success event will never fire.  Another caveat: the batch data can expire in Redis **before** all jobs are successful, meaning callbacks will not be fired.  By default batch data expires after 72 hours; this is one case where extending batch expiration may be necessary.

See [[Batches]] for details on the Sidekiq::Batch::Status object passed into those callbacks.

# Pub/Sub

The result of every batch and batch job is sent to the `batch-#{bid}` channel in Redis.  If you want to follow the progress of a batch **in real-time**, your code can subscribe to that channel and update the user.  Sidekiq sends three messages:

 * `+` - a job succeeded
 * `-` - a job failed (and might be retried)
 * `!` - the batch is considered complete now (all jobs have executed)

```ruby
# NB: this is a blocking, infinite loop.
Sidekiq.redis do |conn|
  conn.psubscribe("batch-*") do |on|
    on.pmessage do |pattern, channel, msg|
      # channel = 'batch-123456789'
      # msg = '-', '+' or '!'
      if msg == "!"
        conn.punsubscribe
        # a batch has completed, do something with it.
        bid = channel.match(/batch-(.+)/)[1]
        finalize_batch(bid)
      end
    end
  end
end
```

# Example Webhook Payload

When the webhook posts to the designated URL the following payload is sent as well.

```ruby
{
  "is_complete" => true,
  "bid" => "a96334571684a3d3",
  "total" => 2,
  "pending" => 0,
  "description" => "Batch description ...",
  "failures" => 0,
  "created_at" => 1379023745.957226,
  "fail_info" => nil,
  "batch" => {
    "is_complete" => true,
    "bid" => "a96334571684a3d3",
    "total" => 2,
    "pending" => 0,
    "description" => "Batch description ...",
    "failures" => 0,
    "created_at" => 1379023745.957226,
    "fail_info" => nil
  }
}
```