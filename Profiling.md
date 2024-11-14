This page is a work in progress and does not reflect reality... yet.

***


Since the dawn of time, it has been effectively impossible to profile a job running in production Sidekiq because Ruby did not offer a thread-safe profiling API.

Until Ruby 3.3 and Sidekiq **TBD**! Here's how.

# Prepare

Add Vernier to your `Gemfile`:

```ruby
gem "vernier", "~> 1.3"
```

# Run

1. Start Sidekiq in production.
2. Open a production console.
3. Pick a job type you wish to profile and kick off a job with a special option:

```
$ bundle exec rails console
> HardJob.set(profile: "token").perform_async("mike", 2, nil)
```

The purpose of `token` is to associate profile data to **you** and makes it easier to find your data if other team members are also profiling their jobs. Typically I just use "mike" as my token.


# Data Model

The profiler output is stored in Redis as a Hash with key "token-jid", e.g. "mike-1234567890abcdef".

```
#{token}-#{jid}:
{
  started_at: <timestamp>,
  token: <token>,
  data: <gzip'd JSON>,
  jid: <jid>,
  type: <jobtype>,
  sid: <storeid> # the profile's storage id at profiler.firefox.com
}
```

The profiler output data can be large so Sidekiq uses gzip to compress it for storage, be careful not to profile every job and quickly fill up your Redis! Profiling data expires after 24 hours.

If your job retries many times, every execution will overwrite that hash with new data. You may wish to include `retry: false` to disable automatic retries.

## Web UI

The Web UI provides a new Profiles tab with a listing of all profile recordings in Redis. You can click the View button and see your profile in the Firefox Viewer or download the profile's raw JSON for further analysis.

<img width="1065" alt="Screenshot 2024-11-14 at 5 39 16 PM" src="https://github.com/user-attachments/assets/877e10b6-8bd6-4f3a-871c-e4824a3df9ef">


## Profile Data and Security

Firefox Profiler is a complex JavaScript SPA which can't be maintained or distributed by the Sidekiq project.
Instead Sidekiq uses the public instance at `profiler.firefox.com` which is run and maintained by Mozilla. When you click the View button in the Web UI, your profile data is uploaded to p.f.c for viewing. Profiling data generally does not contain anything sensitive but it does contain the names of your application classes and methods. It should never contain any application data.

I'm not aware of any official data retention policy from Mozilla for your uploaded profiles. Your profiling data does not leave your system until you click View. You can use the Data button to see the raw JSON.