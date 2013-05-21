sidekiq provides simple and efficient message processing for Ruby applications.  It aims to be compatible with Resque where possible to leverage existing code and monitoring tools.

It is very efficient because it is multi-threaded.  Instead of using 20 processes, you just have one process with 20 threads.  Yes, you will see a **big improvement**, even with Ruby 1.9's GIL.

Read for more info:

* [Getting Started](wiki/Getting-Started)
* [Advanced Options](wiki/Advanced-Options)
* [Best Practices](wiki/Best-Practices)
* [Delayed Extensions](wiki/Delayed-Extensions)
* [Error Handling](wiki/Error-Handling)
* [Resque Compatibility](wiki/Resque-Compatibility)
* [Deployment](wiki/Deployment)
* [Scheduled Jobs](wiki/Scheduled-Jobs)
* [Internals](wiki/Internals)
* [API](wiki/API)
* [Middleware](wiki/Middleware)
* [Monitoring](wiki/Monitoring)
* [Logging](wiki/Logging)
* [Signals](wiki/Signals)
* [FAQ](wiki/FAQ)
* [Testing](wiki/Testing)
* [Problems and Troubleshooting](wiki/Problems-and-Troubleshooting)
* [Testimonials](wiki/Testimonials) - Sidekiq success stories, add yours!
* [Related Projects](wiki/Related-Projects) - 3rd party add-ons for Sidekiq

## Sidekiq Pro

* [Pro Customers!](wiki/Pro-Customers)
* [Batches](wiki/Batches)
* [Notifications](wiki/Notifications)
* [Metrics](wiki/Metrics)
* [Reliability](wiki/Reliability)
* [Pro FAQ](wiki/Pro-FAQ)
* [[Sidekiq Pro collaboration]]