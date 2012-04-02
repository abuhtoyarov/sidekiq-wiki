# Frequently Asked Questions

## How does sidekiq compare to resque or delayed_job?

Essentially all three perform the same task, asynchronous message processing, but go about it differently:

1. delayed_job uses your SQL database for storage and processes messages in a single-threaded process.  It's simple to set up but the performance and scalability aren't great.  I would not use delayed_job for systems processing 100,000s of messages/day.
1. resque uses redis for storage and processes messages in a single-threaded process.  The redis requirement makes it a little more difficult to set up, compared to delayed_job, but redis is far better as a queue than a SQL database.  Being single-threaded means that processing 20 messages in parallel requires 20 processes, which can take a lot of memory.
1. sidekiq uses redis for storage and processes messages in a multi-threaded process.  It's just as easy to set up as resque but more efficient in terms of raw processing speed.  Your worker code does need to be thread-safe.

## What kind of performance can I expect to see with sidekiq?

My initial performance testing shows about 160,000 msg/min with a no-op worker and 25 threads on Ruby 1.9.3.  JRuby 1.6.6 does about 200,000 msg/min with the same setup.

The sidekiq client API can push about 500,000 msg/min.

## How does Sidekiq compare to girl_friday?

girl_friday uses the same underlying design as Sidekiq, threads and actors, but girl_friday is designed to run as a set of threads inside your Rails process.  Sidekiq is a more traditional message processor; it runs as a separate long-running process, independent from your Rails process.

## How can I schedule jobs to run in the future?

I don't feel scheduling is something to build into Sidekiq core but I've written [a basic example](/mperham/sidekiq/blob/master/examples/scheduling.rb) of how I would use the `whenever` gem to kick off jobs in Sidekiq.  [sidekiq-scheduler](https://github.com/yabawock/sidekiq-scheduler) is another project which wraps Sidekiq and allows scheduling jobs at arbitrary times in the future.

## Why Sidekiq over Multi-threaded Resque?

Back at Carbon Five I worked on [improving Resque to use threads instead of forking](http://blog.carbonfive.com/2011/09/16/improving-resques-memory-efficiency/). That project was the basis for Sidekiq. I would suggest using Sidekiq over that fork of Resque for a few reasons:

* MT Resque's last commmit was 7 months ago as of this writing. Sidekiq's last commit was 40 minutes ago. I'm not going to work on MT Resque; I'm focusing on Sidekiq. MT Resque was a one-off & will not receive my support.
* Sidekiq was built from the ground up to use threads via Celluloid.
* Since Sidekiq uses Celluloid, and Celluloid hopes to support the other Ruby implementations (Rubinius & JRuby) that have a real threading model, Sidekiq will inherit that support.
* Sidekiq has [middleware](/mperham/sidekiq/wiki/Middleware), which lets you do cool things in the job lifespan. Resque doesn't support middleware like this natively.

In short, I've moved on, and I hope you move on with me.