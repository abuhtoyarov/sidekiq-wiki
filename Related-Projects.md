A number of gems provide additional Sidekiq functionality:

### Async Email
* [**Devise Async** by Marcelo Silveira](https://github.com/mhfs/devise-async): Send Devise's emails in background. Supports Resque, Sidekiq and Delayed::Job

### Unique Jobs
* [**Sidekiq Middleware**](https://github.com/krasnoukhov/sidekiq-middleware): Unique jobs for Sidekiq
* [**Sideki Unique Jobs**](https://github.com/form26/sidekiq-unique-jobs): Unique jobs for Sidekiq

### Failures
* [**Sidekiq Failures**](https://github.com/mhfs/sidekiq-failures): Keeps track of Sidekiq failed jobs and adds a tab to the Web UI to let you browse them. Makes use of Sidekiq's custom tabs and middleware chain.

### Mongoid
* [**Kiqstand** by Mongoid](https://github.com/mongoid/kiqstand): Kiqstand is a middleware for Sidekiq for use with Mongoid 3

### Heroku
* [**Sidekiq Heroku Autoscaler**](https://github.com/JustinLove/autoscaler): Autoscale your Sidekiq workers on Heroku, even down to zero, if there are no jobs to process.

**Add yours here!**