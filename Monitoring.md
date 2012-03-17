Sidekiq comes with a Sinatra application that can display the current state of a Sidekiq installation.

# Rails 3

 * Add `slim` and `sinatra` (and `sprockets` if you are on Rails 3.0) to your Gemfile
 * Add the following to your `config/routes.rb`:
```ruby
  require 'sidekiq/web'
  mount Sidekiq::Web => '/sidekiq'
```

# Standalone

Here's an example `config.ru` for booting Sidekiq::Web in your choice of Rack server:

```ruby
require 'sidekiq'

Sidekiq.configure_client do |config|
  config.redis = { :size => 1 }
end

require 'sidekiq/web'
run Sidekiq::Web
```

If you do everything right, you should see a UI like this:

![The UI](http://d3j5vwomefv46c.cloudfront.net/photos/full/533145720.jpg?key=1024593&Expires=1331954620&Key-Pair-Id=APKAIYVGSUJFNRFZBBTA&Signature=wL~UqsTho8PZLNb9dO3D2--mzt~voKF8AhAOGIi0uIAiVK1iCzEFLOWqjeRVDdPeoy5tpOXHpihTnyvkywYu3juJ69ojFavh2Sj0TvR0LVhwEYU0TQcbwuHAWl60D-GCUq4DLYFE8q6GTWjpsyhi2NeZIopQV2hFsVDwkrK4vSY_)