Starting with v7.3, Sidekiq allows jobs to declare themselves as Iteratable. This means that the job can be decomposed into a sequence of elements to process; Sidekiq can stop and restart the job anywhere within this sequence. This makes deployments with long-running jobs much safer and cleaner, as long as those long-running jobs are Iteratable.

> This functionality was donated and adapted from @fatkodima's `sidekiq-iteration` gem. Many thanks to him for his generosity.

## Setup

Your job should include the Iteratable module:

```ruby
class ProcessCsv
  include Sidekiq::Job
  include Sidekiq::Job::Iteratable

  def build_enumerator(*kwargs)
  end
end
```

TODO

## Enumerator Support

Explain CSV, ActiveRecord, Batches, etc.

## Notes

* See also Shopify's [job-iteration](https://github.com/Shopify/job-iteration) gem.