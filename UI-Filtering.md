Sidekiq's retry set is very handy to diagnose and fix bugs in your code but it can fill up with hundreds or thousands of jobs, making it difficult at times to find the jobs you want to focus on.

Sidekiq Pro allows you to filter the jobs in the Retry and Scheduled sets to see only the jobs you care about:

![filtering](https://f.cloud.github.com/assets/2911/1619465/f47529f2-5657-11e3-8cd1-33899eb72aad.png)

Just type any substring that can be found in the job data: the worker class, a snippet of the arguments, etc.

**Note: you must be running Redis 2.8.  The filter box does not show at all if an earlier version is detected.**

You will also need to add `require 'sidekiq/pro/web'` somewhere in your app boot process as illustrated by [Batches Monitoring](https://github.com/mperham/sidekiq/wiki/Batches#monitoring)