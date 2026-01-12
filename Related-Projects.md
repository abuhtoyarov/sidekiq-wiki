A number of 3rd party gems provide additional Sidekiq functionality.  Please note these gems (1) may not work with Sidekiq's commercial functionality; (2) may dramatically hurt Sidekiq's scalability and performance; (3) may not be maintained.

### ActiveRecord and Transactions
* [**sidekiq-staged_push**](https://github.com/adamniedzielski/sidekiq-staged_push): Implements a strategy of pushing jobs to Redis that involves an intermediary database table. This allows you to leverage the power of Sidekiq while still treating your jobs as if they were stored in the database for the purpose of transactions.

### Async Email & File Processing
* [**Devise Async**](https://github.com/mhfs/devise-async): Send Devise's emails in background. Supports Resque, Sidekiq and Delayed::Job
* [**Carrierwave Backgrounder**](https://github.com/lardawge/carrierwave_backgrounder): Offload CarrierWave's image processing and storage to a background process using Delayed Job, Resque, Sidekiq, Qu, Queue Classic or Girl Friday
* [**Ryespy**](https://github.com/tiredpixel/ryespy): IMAP, FTP, Amazon S3, Google Cloud Storage, Google Drive, Rackspace Cloud Files listener.
* [**SidekiqSendMail**](https://github.com/pgeraghty/sidekiq_send_mail): Render mail then serialize it for dispatch by Sidekiq.

### Benchmark
* [**Sidekiq Benchmark**](https://github.com/kosmatov/sidekiq-benchmark): Adds benchmarking methods to Sidekiq workers, keeps metrics and adds tab to Web UI to let you browse them

### Batch status
* [**Sidekiq::TrackableBatch**](https://github.com/darrhiggs/sidekiq-trackable_batch#usage): Access detailed, up-to-date information about a Sidekiq::Batch as it runs. (Requires [Sidekiq Pro](http://sidekiq.org/products/pro))

### Deployment
* [**Sidekiq Capistrano**](https://github.com/seuros/capistrano-sidekiq): Sidekiq integration for Capistrano

### Execution ordering
* [Sidekiq::Sequence](https://github.com/joelmoss/sidekiq-sequence/): provides a simple yet powerful framework to run a sequence of Sidekiq jobs, where each job runs only when the previous job successfully completes.
* [**Gush**](https://github.com/pokonski/gush): Gush is a parallel workflow runner built on top of Sidekiq. Created for running complex processes with multiple dependencies per job. See [example](https://github.com/pokonski/gush#defining-workflows)
* [**Batsir**](https://github.com/jwkoelewijn/batsir): Batsir is an execution platform for stage based filter queue execution. It is based on the Pipes and Filters patterns, and makes it possible to create multiples Pipes and Filters (called Stages) that can be invoked asynchronously using so called inbound Acceptors. Acceptors are started automatically and will send a payload into the filter chain, after which the (possibly) transformed message will be processed by the so called outbound Notifiers. Notifiers can be used to asynchronously send a message to another stage, as long as corresponding inbound Acceptors have been configured.
* [**Sidekiq Superworker**](https://github.com/socialpandas/sidekiq-superworker): Chain together Sidekiq workers in parallel, serial, and batch configurations using an expressive DSL.
* [**Sidekiq::Promise**](https://github.com/jamesotron/sidekick-promise): _[archived]_ Turn individual workers into Async promises that can be coordinated using promise flows.
* [**sidekiq-grouping**](https://github.com/gzigzigzeo/sidekiq-grouping): Lets you group similar tasks to run them all as a single task. Is useful to reduce number of similar counter update queries, grouping separate background indexing queries into a bulks, etc.
* [**sidekiq-merger**](https://github.com/dtaniwaki/sidekiq-merger): Merge tasks occurring before the execution time. Useful especially for bulk notifications.
* [**sidekiq_workflows**](https://github.com/easymarketing/sidekiq_workflows): Adding a workflow API on top of Sidekiq **Pro**. Unlike other gems, this one has been created specifically to integrate with Sidekiq Pro's batches.
* [ruby-reactor](https://github.com/arturictus/ruby_reactor) - Ruby Reactor implements the Saga pattern with compensation-based error handling and DAG-based execution planning. It supports async execution via Sidekiq and persistence via Redis.

### Heroku
* [**Sidekiq Heroku Autoscale**](https://github.com/gmac/sidekiq-heroku-autoscale): Dynamically start, stop, and scale Heroku Sidekiq dynos based on jobs in the queue (an updated take on the [**autoscaler**](https://github.com/JustinLove/autoscaler) project).
* [**Judoscale**](https://elements.heroku.com/addons/judoscale): Heroku add-on that autoscales web and worker dynos with minimal setup.

### Heroku High Availability
* [**Sidekiq Multi-Redis Client**](https://github.com/kevinzen/sidekiq-multi-redis-client): Allows you to specify two redis locations and have the client code 1) alternate sending jobs between the two redis instances, and 2) automatically failover to submitting jobs to the remaining instance in case one goes away.

### Mongoid
* [**Kiqstand** by Mongoid](https://github.com/mongoid/kiqstand): Kiqstand is a middleware for Sidekiq for use with Mongoid 3

### Monitoring
* [**Sidekiq Monitor**](https://github.com/socialpandas/sidekiq_monitor): Advanced monitoring for Sidekiq that lets you filter, search, and sort jobs by many attributes, view error backtraces, set job completion metadata, and more.
* [**Sidekiq Spy**](https://github.com/tiredpixel/sidekiq-spy): Sidekiq monitoring in the console. A bit like Sidekiq::Web. But without the web.
* [**Sidekiq Monitor Stats**](https://github.com/harvesthq/sidekiq-monitor-stats): Add a json endpoint with useful metrics for monitor scripts. Here are [some sensu scripts](https://github.com/sensu/sensu-community-plugins/tree/master/plugins/sidekiq) to consume this api and raise warnings when Sidekiq is having problems and track useful metrics.
* [**Attentive Sidekiq**](https://github.com/twonegatives/attentive_sidekiq): A Sidekiq extension for monitoring/logging lost jobs (the ones started but not finished and disappeared from redis).
* [**Sidekiq InfluxDB**](https://github.com/vassilevsky/sidekiq-influxdb): Sidekiq server middleware that pushes executed job metrics to an [InfluxDB](https://www.influxdata.com/time-series-platform/influxdb/) database.
* [**Sidekiq Prometheus exporter**](https://github.com/Strech/sidekiq-prometheus-exporter): A Sidekiq extension for exposing Prometheus formatted stats to be scrapped.
* [**general ruby Prometheus exporter**](https://github.com/discourse/prometheus_exporter): A general purpose ruby exporter for Prometheus metrics with [Sidekiq integration](https://github.com/discourse/prometheus_exporter#sidekiq-metrics).
* [**sidekiq_queue_metrics**](https://github.com/ajitsing/sidekiq_queue_metrics): Lets you monitor individual sidekiq queue metrics along with failures in each queue.
* [**sidekiq-job_alert**](https://github.com/arthurbryant/sidekiq-job_alert): Send alert to Slack if too many waiting jobs or dead jobs.
* [**yabeda-sidekiq**](https://github.com/yabeda-rb/yabeda-sidekiq) — plugin collecting cluster and process-level metrics and exposing them via [yabeda](https://github.com/yabeda-rb) adapters to monitoring system of your choice: Prometheus, NewRelic, DataDog…

### Prioritization
* [**Sidekiq Priority**](https://github.com/socialpandas/sidekiq-priority): Prioritize Sidekiq jobs within queues.
* [**sidekiq-apriori**](https://github.com/enova/sidekiq-apriori): Sidekiq middleware to prioritize jobs using the facilities built into sidekiq. Additional hooks to simplify active record & worker classes.
* [**Sidekiq Prioritized Queues**](https://github.com/publitas/sidekiq-prioritized_queues): Adds numeric based priorities to your jobs.
* [**Dynamic priority within a queue**](https://github.com/vireshas/sidekiq-addons): Dynamically change job priority with in the same queue.

### Queue control
* [**Sidekiq Custom Queue**](https://github.com/evansagge/sidekiq-custom-queue): A Sidekiq plugin for allowing workers to define custom/dynamic queues based on the queued message.
* [**Sidekiq Canary**](https://github.com/dmathieu/sidekiq-canary): A Sidekiq plugin for doing canary deployments

### Queue limits
* [**Sidekiq Limit Fetch**](https://github.com/brainopia/sidekiq-limit_fetch): Restrict number of workers which are able to run specified queues simultaneously. You can pause queues and resize queue distribution dynamically. Also tracks number of active workers per queue. Supports global mode (multiple Sidekiq processes). There is an additional blocking queue mode.
* [**Sidekiq Throttler**](https://github.com/gevans/sidekiq-throttler): Sidekiq::Throttler is a middleware for Sidekiq that adds the ability to rate limit job execution on a per-worker basis.
* [**sidekiq-rate-limiter**](https://github.com/enova/sidekiq-rate-limiter): Redis backed, per worker rate limits for job processing.
* [**Sidekiq::Throttled**](https://github.com/sensortower/sidekiq-throttled/): Concurrency and threshold throttling.
* [**Sidekiq Worker Limiter**](https://github.com/blacklee/sidekiq_worker_limiter): An extremely simple way to limit the 
 concurrency of specified workers.

### Recurring jobs
* [**Sidekiq Enterprise**](https://github.com/sidekiq/sidekiq/wiki/Ent-Periodic-Jobs): the official Sidekiq solution for cron jobs
* [**Sidekiq Cron**](https://github.com/ondrejbartas/sidekiq-cron): Schedule recurring jobs for Sidekiq workers using cron notation.
* [**Sidekiq Scheduler**](https://github.com/Moove-it/sidekiq-scheduler)
* [**Sidekiq TIP**](https://github.com/zzet/sidekiq-tip): Perform Sidekiq worker in allowed time interval
* [**Sidecloq**](https://github.com/mattyr/sidecloq): Recurring / Periodic / Scheduled / Cron job extension for Sidekiq

### Dead jobs
* [**Sidekiq::Undertaker**](https://github.com/ThomasKoppensteiner/sidekiq-undertaker): Allows exploring, reviving (retrying) or burying (deleting) dead jobs.

### Ruby
* [**Rubykiq**](https://github.com/karlfreeman/rubykiq): Sidekiq agnostic enqueuing using Redis.

### Non-Ruby
* [**Coffeekiq**](https://github.com/nerdyglasses/coffeekiq): Basic node.js Library that enqueues jobs to Sidekiq.
* [**sidekiq-job-php**](https://github.com/spinx/sidekiq-job-php): PHP library that enqueues/schedules jobs to Sidekiq.
* [**rust-sidekiq**](https://github.com/spk/rust-sidekiq): Rust library that enqueues/schedules jobs to Sidekiq.

### Task status
* [**Sidekiq-Status**](https://github.com/kenaniah/sidekiq-status): Resque-Status-like functionality for Sidekiq, allows you to track job status.
* [**sidekiq_status**](https://github.com/cryo28/sidekiq_status): Yet another rewrite from scratch of resque_status for Sidekiq.

### Unique Jobs
* [**Sidekiq Enterprise**](https://github.com/sidekiq/sidekiq/wiki/Ent-Unique-Jobs)
* [**Sidekiq Middleware**](https://github.com/krasnoukhov/sidekiq-middleware): Unique jobs for Sidekiq
* [**Sidekiq Unique Jobs**](https://github.com/mhenrixon/sidekiq-unique-jobs): Unique jobs for Sidekiq

### Kubernetes
* [**Sidekiq Alive**](https://github.com/arturictus/sidekiq_alive) Liveness probe for Sidekiq in Kubernetes deployments

### Misc
* [**Sidekiq Remove Scheduled**](https://github.com/rohitjangid/sidekiq_remove_scheduled): Remove scheduled jobs easily
* [**sidekiq-retries**](https://github.com/govdelivery/sidekiq-retries): a Retry middleware with more flexible retry handling.
* [**sidekiq-enqueuer**](https://github.com/richfisher/sidekiq-enqueuer): A Sidekiq Web extension to enqueue/schedule jobs with custom perform params in Web UI. Support both Sidekiq::Worker and ActiveJob.
* [**sidekiq-worker-killer**](https://github.com/klaxit/sidekiq-worker-killer): Memory leaks are very hard to tackle in Ruby and we often find ourselves with growing memory consumption. Instead of spending herculean efforts fixing them, why not kill your processes when they got to be too large ?
* [**sidekiq-logstash**](https://github.com/iMacTia/sidekiq-logstash): Sidekiq plugin to log Structured logs in Logstash formatting.
* [**sidekiq-iteration**](https://github.com/fatkodima/sidekiq-iteration): Make your long-running jobs interruptible and resumable by design.

[**Add yours here!**](https://github.com/sidekiq/sidekiq/wiki/Related-Projects/_edit)

Previous: [[Testimonials]]
