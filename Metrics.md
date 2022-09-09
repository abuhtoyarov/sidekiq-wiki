Sidekiq 7.0 introduces a subsystem for gathering job execution data **for the last hour** along with a new Metrics tab within the Web UI to explore this data. The data is designed to help you answer a few questions:

- Which type of jobs executed?
- Which type of jobs took the most amount of time to execute?
- How has the performance of Job X changed recently?
- When did any deploys occur during this time?

## Metrics Home

The Metrics home page shows a graph and table, focused on the Total Execution Time per Job Class.

![metrics](https://github.com/mperham/sidekiq/raw/7-0/examples/metrics.png)

Only successful job executions are shown. Failed jobs will have unpredictable performance and showing them might cause a false sense of performance regression.

In this graph, we can see most of the jobs look very healthy but one job `SlowJob` looks very suspicious. Click its name in the table row to get more detail.

## Metrics Job Detail

The detail page shows an overall histogram of runtimes for the past hour along with a bubble graph of fine-grained data per minute for the given job class. Lower is faster and fatter bubbles mean more executions. Ideally you want nice fat bubbles at the bottom of the graph with little variation.

Note that SlowJob has a bunch of executions which are very fast (see the 20ms bar) but a bunch of slower executions which range from 750ms to 13sec. The very fast executions usually mean you are returning early in the `perform` method, that's normal and ok. The slower grouping is unpredictable job runtime and something you might want to diagnose in order to better understand your application performance.

Sidekiq stores execution times using a "bucket histogram". Each bucket represents the count of jobs which executed within the timespan represented by that bucket. The first bucket represents 0-20 ms and each bucket increases by 1.5x, the second bucket is 20-30 ms, the third is 30-45 ms, etc. See `lib/sidekiq/metrics/shared.rb` for implementation details.

![metrics for job](https://github.com/mperham/sidekiq/raw/7-0/examples/metrics_job.png)

## Deploys

Sidekiq provides a simple API so capistrano scripts or similar can mark a deploy. The Metrics graphs will show a vertical line at that point in time so sudden changes can be correlated. If the current directory is a Git repo, here's a simple script which will label mark each deploy with the current git SHA and commit subject (e.g. "d0f12ab3 Add foo to bar"):

```ruby
require "sidekiq/metrics/deploy"
gitdesc = `git log -1 --format="%h %s"`.strip
Sidekiq::Metrics::Deploy.new.mark(label: gitdesc)
```

## Contributing

The Metrics subsystem is brand new and rough right now.
It's ripe for improvement!
I am especially interested in high-quality graphs and visualizations in the Web UI.
Here's how to contribute:

1. Fork and clone the repo: `git clone git@github.com:USERNAME/sidekiq.git`
2. Pull down all dependencies: `bundle && cd myapp && bundle`
3. Start the Web UI: `bin/rails s`
4. Start Sidekiq: `bundle exec sidekiq`
5. Create a non-stop set of jobs to collect data: `while true; do bundle exec rake seed_jobs; sleep 240; done`
6. Open [[http://localhost:3000/sidekiq/metrics]]

Refresh the Metrics page over the next few minutes as jobs are performed and metrics data streams into Redis.
The Ruby code is in `lib/sidekiq/metrics`. The Web UI is in `web/views/metrics*.erb`.