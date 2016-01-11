Sometimes, for testing purposes, you would want to manipulate some aspects of sidekiq quickly from the Rails console. Here are some useful commands:

* clear the default queue - `Sidekiq::Queue.new('default').clear`
* clear the retry set - `Sidekiq::RetrySet.new.clear`
* clear the scheduled set - `Sidekiq::ScheduledSet.new.clear`
* reset dashboard statistics: `Sidekiq::Stats.new.reset`
