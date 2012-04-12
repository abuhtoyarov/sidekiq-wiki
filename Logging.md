Sidekiq is a multi-threaded system which means you have a lot of things happening concurrently.  To make debugging in that type of environment, Sidekiq uses a custom logger which outputs additional information:

    UTC Timestamp------- PID-- ThreadID----- LLvl  YourKlass- MessageID----
    2012-03-02T19:40:45Z 32515 TID-oveahmcxw INFO: HardWorker MSG-oveaivtrg start
    2012-03-02T19:40:45Z 32515 TID-oveajt7ro INFO: HardWorker MSG-oveaish94 start    
    2012-03-02T19:40:55Z 32515 TID-oveahmcxw INFO: HardWorker MSG-oveaivtrg done: 10.003 sec
    2012-03-02T19:40:55Z 32515 TID-oveajt7ro INFO: HardWorker MSG-oveaish94 done: 10.002 sec

All timestamps are in UTC.  Timezones suck.

If you have an error and need to examine the logs, you can use grep/ack to focus on the events in a particular thread or particular message.

# Log File

To log to a file rather than STDOUT add something like this:

```ruby
Sidekiq::Util.logger = Logger.new(File.join(Rails.root, "/log/sidekiq.log"))
Sidekiq::Util.logger.level = Logger::INFO
Sidekiq::Util.logger.formatter = Sidekiq::Util::Pretty.new
```