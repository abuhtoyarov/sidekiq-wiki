Sidekiq Pro 1.9.0 supports jobs which expire after a certain length of time.  

## Use Cases

1. Perhaps you want to expire a cache which has a TTL of 30 minutes with a Sidekiq job.  If the job doesn't process successfully within 30 minutes, there's no point in continuing to execute the job.
2. You use a Sidekiq job to send a daily digest email.  If the job doesn't execute within 24 hours, perhaps you want to skip that day as the user might only care about the latest digest.

## Usage

Require the feature in your initializer:

```ruby
require 'sidekiq/pro/expiry'
```

## Defining Expiration

Statically:

```ruby
class SomeWorker
  sidekiq_options expires_in: 1.hour
  ...
end
```

Dynamically, per job:

```ruby
Sidekiq::Client.push('class' => SomeWorker, 'args' => [...], 'expires_in' => 1.day)
Sidekiq::Client.push('class' => SomeWorker, 'args' => [...], 'expires_at' => 1.day.from_now.to_f)
```

`expires_in` must be a relative time, not an absolute timestamp.  Alternatively you can set `expires_at` to an absolute timestamp.

Expiration knows about scheduled jobs: schedule a job to run two hours from now with a one hour expiration and it will expire **three** hours from now.

## Caveats

Fair warning, if a job expires and was part of a batch, that batch will never succeed.