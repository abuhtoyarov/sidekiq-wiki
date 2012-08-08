Sidekiq comes with a Sinatra application that can display the current state of a Sidekiq installation.

# Rails 3

Add `slim` and `sinatra` (and `sprockets` if you are on Rails 3.0) to your Gemfile

```ruby
gem 'slim'
# if you require 'sinatra' you get the DSL extended to Object
gem 'sinatra', :require => nil
```

Add the following to your `config/routes.rb`:

```ruby
  require 'sidekiq/web'
  mount Sidekiq::Web => '/sidekiq'
```


### Security

In a production application you'll likely want to protect access to this information. You can use the constraints feature of routing to accomplish this:

```ruby
constraint = lambda { |request| request.env["warden"].authenticate? and request.env['warden'].user.admin? }
constraints constraint do
  mount Sidekiq::Web => '/sidekiq'
end
```

The above example uses Devise and checks a `User` model instance that responds to `admin?`.  Here's an example using Authlogic:

```ruby
# lib/admin_constraint.rb
class AdminConstraint
  def matches?(request)
    return false unless request.cookies['user_credentials'].present?
    user = User.find_by_persistence_token(request.cookies['user_credentials'].split(':')[0])
    user && user.admin?
  end
end

# config/routes.rb
require "admin_constraint"
mount Sidekiq::Web => '/sidekiq', :constraints => AdminConstraint.new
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

***

If you do everything right, you should see this in your browser:

![Web UI](https://github.com/mperham/sidekiq/raw/master/examples/web-ui.png)

# Nagios

Below is a collection of nagios checks that includes [check_sidekiq_queue](https://github.com/wanelo/nagios-checks/blob/master/check_sidekiq_queue) script, which validates that a given queue depth is within a particular range. It's a simple shell script that uses redis-cli command line tool, and does not have any dependency on ruby.

[https://github.com/wanelo/nagios-checks](https://github.com/wanelo/nagios-checks)