These are basic concepts you need to understand to use Sidekiq effectively:

* **server** - a Sidekiq process which pulls jobs from Redis and performs them.
* **client** - a process which pushes jobs to Redis.  This can be a Rails web process (e.g. puma or unicorn) or a Sidekiq server process (since a job can create other jobs)
* **Worker** - a Ruby class which can perform jobs.
* **job** - a [Worker, arguments] pair which is performed by a Sidekiq server process
* **middleware** - code which can execute around when a job is pushed to Redis (client middleware) or when a job is performed (server middleware)