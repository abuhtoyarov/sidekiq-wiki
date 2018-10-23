## job lifecycle
- Processed - successfully completed, and no further action will be taken.
- Failed - the number of times all jobs were executed by Sidekiq and  raised an error. Since the default retry policy is 25, a single job can lead to Failed increasing by 25. It's important to note that a job will never end up in Failed, as it's a purely transitive state. The only possible final states are Processed or Dead.
- Busy - currently processing.
- Enqueued - waiting for a turn in the processing queue (listed in chronological order, by queue).
- Retries - failed, but will be automatically retried sometime in the future (listed in chronological order).
- Scheduled - configured to be run at some point in the future (may be enqueued when their processing time comes up).
- Dead - will no longer be retried but is saved so it can be manually retried at some point in the near future.

![Alt text](https://user-images.githubusercontent.com/2991389/29632389-ddedb250-8810-11e7-8574-b94601ef2d8d.png)

## 注意事项
###  证明改变`worker`后重启`Sidekiq` ，之前的`job`用的是新的`worker`的代码
#### 第一步
新建一个`TestWorker`，作用就是输出`A`
```
class TestWorker
  include Sidekiq::Worker

  def perform()
    puts '=======================================A======================================'
  end
end
```
#### 第二步
进入`rails console`，约定1分钟后执行
```
TestWorker.perform_in (Time.now + 60.seconds)
```
#### 第三步
关闭`Sidekiq`，并修改`worker`，使其输出`B`
```
class TestWorker
  include Sidekiq::Worker

  def perform()
    puts '=======================================B======================================'
  end
end
```
#### 第四步
重启`Sidekiq`，看输出
![Alt text](https://user-images.githubusercontent.com/10556018/47346040-ca4e1a00-d6de-11e8-9363-f014bf8bcbe9.png)

#### 结论
由上图可得，输出的是`B`
由此可以看出，`Redis`队列里存的只是`worker`的参数和名字，具体执行`worker`的时候，再去拿`worker`的代码
### 优雅、安全的shut down `Sidekiq`
1. 在部署流程中尽早的发送`TSTP`信号，它会告诉`Sidekiq`停止接收新任务，然后继续执行手头的`job`直到结束
2. 在部署流程中尽可能迟的发送`TERM`信号，它会告诉`Sidekiq`在N秒后exit

在你的部署流程中使用`TSTP`+`TERM`会保证`Sidekiq`N秒后一定会exit，如果N秒后这个`job`还没有执行完毕，`Sidekiq`会把这个`job`返还给`Redis`
```
kill -TSTP pid
//defaults to 8 seconds
kill -TERM pid
//25 seconds
kill -TERM -t 25 pid
```

>The TSTP signal is sent to a process by its controlling terminal to request it to stop temporarily. It is commonly initiated by the user pressing Control-Z. Unlike SIGSTOP, this process can register a signal handler for or ignore the signal.

>The TERM signal is sent to a process to request its termination. Unlike the KILL signal, it can be caught and interpreted or ignored by the process. This signal allows the process to perform nice termination releasing resources and saving state if appropriate. It should be noted that SIGINT is nearly identical to SIGTERM.

### 保持`job`参数的简单
- `Sidekiq`传递给`Redis`的数据首先会使用`JSON.dump`去处理
- `Redis`传递给`Sidekiq`的数据会使用`JSON.load`去处理

所以不要传递`symbols, named parameters or complex Ruby objects (like Date or Time!)`
```
//bad
quote = Quote.find(quote_id)
SomeWorker.perform_async(quote)

//good
SomeWorker.perform_async(quote_id)
```
### 保持`job`的`幂等性`和`事务性`
- 幂等性：无副作用的运行多次
- 事务性：要么都成功，要么都失败

## `pro`版本优点
### 更好的可靠性
#### `Sidekiq`客户端推送`job`到`Redis`
##### 问题描述
当从`Sidekiq`客户端推送`job`到`Redis`时，如果出现网络问题，`job`将会丢失
##### 解决方案
客户端会维护一个`job`队列，只有推送成功，`job`才会出队
##### 具体配置
```
Sidekiq::Client.reliable_push! unless Rails.env.test?
```
#### `Sidekiq`具体执行`job`时从`Redis`消费
##### 问题描述
`Sidekiq`正在执行一个`job`的时候突然crash，在`Redis`中`job`已经被消费了，但是这个`job`却没有执行完毕，重启`Sidekiq`后这个`job`丢失
##### 解决方案
`Redis`中的队列统一都用的`Lists`数据结构
普通的出队操作是`BRPOP`，`Pro`版本用了`RPOPLPUSH`，区别如下：
```
// BRPOP会对queue这个队列执行出队操作
// RPOPLPUSH会将queue1出队的job在queue2入队
BRPOP queue
RPOPLPUSH queue1 queue2
```
所以本质上`Pro`新增了一个队列来保存正在执行的`job`，只有`job`执行成功后才会真正的出队
##### 具体配置
```
Sidekiq.configure_server do |config|
  config.super_fetch!
end
```
#### `job`从`scheduled queue`到`enqueues queue`
##### 问题描述
当`job`从`scheduled队列`到`等待执行队列`需要跟`Sidekiq`客户端进行两次交互
1. `Sidekiq`客户端请求`job`从`scheduled队列`出队
2. `Sidekiq`客户端请求`job`进入`等待执行队列`

如果两步之间出现问题，很可能丢失这个`job`
##### 解决方案
`Pro`用`Lua`重写了上述两个步骤并且保证其原子性
##### 具体配置
```
Sidekiq.configure_server do |config|
  config.reliable_scheduler!
end
```
### `Expiring Jobs`
过期时间后这个`job`就不再执行了
initializer:
```
require 'sidekiq/pro/expiry'
```
Statically:
```
class SomeWorker
  include Sidekiq::Worker
  sidekiq_options expires_in: 1.hour
  ...
end
```
Dynamically:
```
// expires_in must be a relative time, not an absolute timestamp.
SomeWorker.set(expires_in: 1.day).perform_async(...)
```
### `Web UI`支持搜索
Type any substring that can be found in the job data: the worker class, a snippet of the arguments, etc.
![Alt text](https://camo.githubusercontent.com/7bda9dc773d43df7fcb7d5cb919c1eb217fde270/68747470733a2f2f662e636c6f75642e6769746875622e636f6d2f6173736574732f323931312f313631393436352f66343735323966322d353635372d313165332d386364312d3333383939656237326161642e706e67)
配置：
```
require 'sidekiq-pro'
require 'sidekiq/pro/web'

Your::Application.routes.draw do
  mount Sidekiq::Web => '/sidekiq'
end
```
### `job`运行时的信息实时发送到`Statsd`上
[官方文档](https://github.com/mperham/sidekiq/wiki/Pro-Metrics)
#### Metrics
Sidekiq Pro will send the following metrics for a worker named Foo::BarWorker:
```
jobs.Foo.BarWorker.count => counter
jobs.Foo.BarWorker.success => counter
jobs.Foo.BarWorker.failure => counter
jobs.Foo.BarWorker.perform => gauge (time)
jobs.Foo.BarWorker.perform_count => counter
jobs.Foo.BarWorker.perform_sum => counter
jobs.count => counter
jobs.success => counter
jobs.failure => counter
```
#### 配置
Sidekiq Pro can send runtime metrics to Statsd for distribution. Set up a global metrics handler and add the middleware to track job execution.
```
require 'datadog/statsd' # gem 'dogstatsd-ruby'
Sidekiq::Pro.dogstatsd = ->{ Datadog::Statsd.new("metrics.example.com", 8125) }

Sidekiq.configure_server do |config|
  config.server_middleware do |chain|
    require 'sidekiq/middleware/server/statsd'
    chain.add Sidekiq::Middleware::Server::Statsd
  end
end
```
### `Pro` API
[官方文档](https://github.com/mperham/sidekiq/wiki/Pro-API)
```
jid = MyWorker.perform_async
queue = Sidekiq::Queue.new
queue.delete_job(jid)

MyWorker.perform_async
queue = Sidekiq::Queue.new
queue.delete_by_class(MyWorker)
```
### Batches
[官方文档](https://github.com/mperham/sidekiq/wiki/Batches)
 You can create a set of jobs to execute in parallel and then execute a callback when all the jobs are finished.

@(西瓜创客)