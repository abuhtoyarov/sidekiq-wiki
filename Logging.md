Sidekiq is a multi-threaded system which means you have a lot of things happening concurrently.  To make for easier debugging in that type of environment, Sidekiq uses a custom logger which outputs additional information:

    UTC Timestamp------- PID-- ThreadID----- LLvl  YourKlass- JobID--------
    2012-03-02T19:40:45Z 32515 TID-oveahmcxw INFO: HardWorker JID-oveaivtrg start
    2012-03-02T19:40:45Z 32515 TID-oveajt7ro INFO: HardWorker JID-oveaish94 start    
    2012-03-02T19:40:55Z 32515 TID-oveahmcxw INFO: HardWorker JID-oveaivtrg done: 10.003 sec
    2012-03-02T19:40:55Z 32515 TID-oveajt7ro INFO: HardWorker JID-oveaish94 done: 10.002 sec

By default, the Sidekiq logger logs only to STDOUT.

All timestamps are in UTC. Timezones suck.

## Writing to the log

Workers can use `logger`.

```ruby
class YourWorker
  include Sidekiq::Worker

  def perform
    logger.info "Things are happening."
    logger.debug "Here's some info: #{hash.inspect}"
  end
end
```

## Finding items in the log

If you have an error and need to examine the logs, you can use awk/grep/ack to focus on the events in a particular thread or particular message.

Example - Display all log messages for the `HardWorker` class:

`awk '{ if ($4 == "HardWorker") print $0 }' sidekiq.log`

## Log File

To log to a file rather than STDOUT, specify a log file `-L` on the CLI:

```
bundle exec sidekiq ... -L log/sidekiq.log
```

Or use the `logfile:` option in `config/sidekiq.yml`:

```yaml
---
:verbose: false
:pidfile: ./tmp/pids/sidekiq.pid
:logfile: ./log/sidekiq.log
:concurrency:  25
```

## Syslog

Redirect Sidekiq's output to the `logger` UNIX command to send it to syslog with a 'sidekiq' tag.

```
bundle exec sidekiq 2>&1 | logger -t sidekiq
```

This will not work correctly with Upstart.  If using Upstart, [take a look at this issue](https://github.com/mperham/sidekiq/issues/2957).

**Notes**
* If you're running the command inside a rake task, also don't forget to add an "&" at the end of the line, otherwise the command won't return to the shell

## Turning Off Logging In The Test Environment

Sidekiq's `logger=` defaults to a null Logger, so this is all you have to do:

```ruby
require 'sidekiq/testing'
Sidekiq::Logging.logger = nil
```

If you're using `RSpec` and `Rails` make sure to require `'rspec/rails'` prior to requiring `'sidekiq/testing'`

## Default logger and verboseness

Sidekiq defaults to using Ruby's standard library [`Logger`](http://www.ruby-doc.org/stdlib/libdoc/logger/rdoc/Logger.html). Log levels thus follow the [stdlib documentation](http://www.ruby-doc.org/stdlib/libdoc/logger/rdoc/Logger.html).

In production environments, a log level of `INFO` may be too verbose for your needs. For quieter logs that use less disk space, you can change the log level to only show `WARN` and higher:

```ruby
Sidekiq::Logging.logger.level = Logger::WARN
```

## Customize Logger

Log4r example

```ruby
Sidekiq::Logging.logger = Log4r::Logger.new 'sidekiq'
Sidekiq::Logging.logger.level = Log4r::INFO
```

To output to syslog, add:

```ruby
Sidekiq::Logging.logger.outputters = Log4r::SyslogOutputter.new 'sidekiq', ident: 'worker-name'
```

## Customize Logger Format

Default format:

     "#{time.utc.iso8601} #{Process.pid} TID-#{Thread.current.object_id.to_s(36)}#{context} #{severity}: #{message}\n" 

Use your own formatter:

    Sidekiq.logger.formatter = MyFormatter.new

## Overwrite Default Logger

You can overwrite the default [JobLogger](/mperham/sidekiq/blob/master/lib/sidekiq/job_logger.rb) to customize job duration logging, for instance:

```ruby
Sidekiq.configure_server do |config|
  config.options[:job_logger] = MyJobLogger
end

class MyJobLogger
  def call(item, queue)
    #
    # Optionally add context to all log lines of a given job, in addition to
    # Sidekiq’s default “TID-xxx JID-yyy” context.
    #
    Sidekiq::Logging.with_context("source=#{item['class']}") do
      begin
        start = Time.now
        logger.info('start')
        yield
        logger.info("count#job.success=1 measure#job.duration=#{elapsed(start)}s")
      rescue Exception
        logger.info("count#job.failure=1 measure#job.duration=#{elapsed(start)}s")
        raise
      end
    end
  end

  private

  def elapsed(start)
    (Time.now - start).round(3)
  end

  def logger
    Sidekiq.logger
  end
end
```

Previous: [[Resque Compatibility]] Next: [[Signals]]