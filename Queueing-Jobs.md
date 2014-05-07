Jobs are queued with methods such as the perform_async class method on a worker:

`HardWorker.perform_async('bob', 5)`

Sidekiq will execute queued jobs at some point depending on the exact method called.  There are some important points to note about the execution:

1. Parameters passed are serialised and deserialised by Sidekiq.  Only types which Sidekiq is capable of serialising (see #1 under [Best Practices](https://github.com/mperham/sidekiq/wiki/Best-Practices)) can be passed safely.

2. These are not lambdas / blocks etc.  The environment which the executed code is run in is Sidekiq's, not the original caller's.  Therefore globals, class variables etc. cannot be used, since they will not be available in Sidekiq's environment.

