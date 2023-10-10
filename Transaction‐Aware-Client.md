## Transaction-Aware Client

> **Note:** This feature is currently in _beta_ and might be under active development. While great care has been taken to ensure stability, please handle with care and report any issues you encounter.

The Transaction-Aware Client is a powerful addition to Sidekiq's functionality, enabling the queuing of Sidekiq jobs only when their surrounding Active Record transaction successfully commits.

Remember that transactional job pushing doesn't support `push_bulk` inside transactions to prevent potential excessive memory utilization.

### Usage

To make use of the Transaction-Aware Client feature, include `after_commit_everywhere` in your `Gemfile`.

```ruby
# Gemfile
gem "after_commit_everywhere"
```
In your Sidekiq initializer, invoke:

```ruby
# config/initializers/sidekiq.rb
Sidekiq.transactional_push!
```
For individual job level usage:

```ruby
class MyJob
  include Sidekiq::Job
  sidekiq_options client_class: Sidekiq::TransactionAwareClient
  def perform
    # Your job's code here
  end
end
```

With `Sidekiq::TransactionAwareClient` in use, jobs will not be queued for execution in case of an `ActiveRecord::Rollback` error, ensuring only successfully committed transactions generate Sidekiq jobs.