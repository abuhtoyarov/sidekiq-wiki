Sidekiq Pro 1.2+ adds a few API extensions which execute Lua scripts directly in the Redis process for maximum performance.  **Lua-based features are only available with Redis 2.6+**

* `Sidekiq::Queue#delete_job` - takes a JID and deletes the corresponding job from the given queue, if it exists.  Returns the deleted job or nil.

```ruby
jid = MyWorker.perform_async
queue = Sidekiq::Queue.new
queue.delete_job(jid)
```

* `Sidekiq::Queue#delete_by_class` - takes a class and deletes all corresponding jobs from the queue.  Returns the number of jobs deleted.

```ruby
MyWorker.perform_async
queue = Sidekiq::Queue.new
queue.delete_by_class(MyWorker)
```

To activate the Pro API, require it in your Sidekiq initializer.

    `require 'sidekiq/pro/api`
