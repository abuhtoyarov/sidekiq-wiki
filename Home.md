sidekiq provides simple and efficient message processing for Ruby applications.  It aims to be compatible with Resque where possible to leverage existing code and monitoring tools.

It is very efficient because it is multi-threaded.  Instead of using 20 processes, you just have one process with 20 threads.  Yes, you will see a **big improvement**, even with Ruby 1.9's GIL.

Read for more info:

* [Getting Started](Getting-Started)
* [Advanced Options](Advanced-Options)
* [Best Practices](Best-Practices)
* [Delayed Extensions](Delayed-Extensions)
* [Error Handling](Error-Handling)
* [Resque Compatibility](Resque-Compatibility)
* [Deployment](Deployment)
* [Scheduled Jobs](Scheduled-Jobs)
* [Internals](Internals)
* [Middleware](Middleware)
* [Monitoring](Monitoring)
* [Logging](Logging)
* [Signals](Signals)
* [FAQ](FAQ)
* [Testing](Testing)
* [Problems and Troubleshooting](Problems-and-Troubleshooting)
* [Testimonials](Testimonials) - Sidekiq success stories, add yours!