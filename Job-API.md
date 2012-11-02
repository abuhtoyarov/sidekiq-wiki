Sidekiq provides a low-level Ruby API to manage the contents of Sidekiq's queues within Redis.  Let's say you have a bug that caused 1000s of jobs to be created - you can use this API to prune the contents via rails console or a simple rake task.  See `sidekiq/api` for the code.

## Queues

```ruby
queue = Sidekiq::Queue.new
puts queue.size
queue.each do |job|
  job.delete if job.klass == 'MyBadWorker' && job.args[0] == 'bad arg'
end
```

## Retries and Scheduled Jobs

Prune all retries scheduled to run more than a week from now.

```ruby
retries = Sidekiq::RetrySet.new
retries.each do |job|
  job.delete if job.at > 7.days.from_now
end
```

Find all scheduled jobs to be run in the next 4 hours:

```ruby
delayed = Sidekiq::ScheduledSet.new
delayed.each do |job|
  job.delete if job.at < 4.hours.from_now
end
```