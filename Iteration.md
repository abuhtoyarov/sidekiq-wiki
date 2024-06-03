Starting with v7.3, Sidekiq allows jobs to declare themselves as Iteratable. This means that the job can be decomposed into a sequence of elements to process; Sidekiq can stop and restart the job anywhere within this sequence using a cursor. This makes deployments with long-running jobs much safer and cleaner, as long as those long-running jobs are Iteratable.

> This functionality was donated and adapted from @fatkodima's `sidekiq-iteration` gem which itself was heavily influenced by Shopify's `job-iteration` gem. Many thanks to him and the Shopify engineers who designed and developed this API.

## Setup

Your job should include the `Sidekiq::IteratableJob` module. You will need to provide two methods:

* `build_enumerator` accepts any arguments to the job along with a `cursor` keyword argument. You return an Enumerator of the remaining items to process.
* `each_iteration` accepts an item along with the array of job arguments.

```ruby
class ProcessUsersJob
  include Sidekiq::IterableJob

  def build_enumerator(*args, **kwargs)
    # See also the helper methods in `sidekiq/job/iterable/enumerators.rb`
    array_enumerator(*args, **kwargs)
  end

  def each_iteration(itemid, *args)
    Model.transaction do
      item = Model.find(itemid)
      # Do something with item.
      # Use .transaction to keep database changes idempotent.
    end
  end
end
ProcessUsersJob.perform_async(1,2,3,4)
```

## Persisting state

The updated cursor is persisted to Redis if the job raises an error or every five seconds. The cursor can be anything, an Integer index, a more complex Hash structure, etc. but it must be serializable to JSON.

If your job crashes the Sidekiq process, it's possible for the cursor to be reset to the last savepoint and items to be processed more than once. As always, leverage DB transactions to ensure idempotency and consistent data.

## Enumerator Support

The iteration subsystem provides helper methods to create Enumerators for a few common usecases. See `lib/sidekiq/job/iterable/enumerators.rb` for APIs for ActiveRecord queries, batched AR queries, CSV file processing, etc. If you want to efficiently process millions of DB records in groups of 1000 at a time, there's an API for you!

## Notes

* Shopify's [job-iteration](https://github.com/Shopify/job-iteration) gem.
* fatkodima's [sidekiq-iteration](https://github.com/fatkodima/sidekiq-iteration) gem.