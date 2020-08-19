# Sinatra

Having a modular app with `ApplicationController` that looks similar to the following one

```ruby
class ApplicationController < Sinatra::Base
  configure do
    enable :sessions
    set :views, 'app/views'
    set :public_folder, 'public'

    set :session_secret, ENV['SESS_SECRET']
  end
end
```

you should add the following code to your `config.ru` file to prevent your app from loosing session

```ruby
require 'sidekiq'
require 'sidekiq/web'

run ApplicationController

Sidekiq.configure_client do |config|
  config.redis = { url: "redis://#{ENV['REDIS_HOST']}:#{ENV['REDIS_PORT']}" }
end

Sidekiq::Web.set :sessions, domain: ENV['DOMAIN']
Sidekiq::Web.set :session_secret, ENV['SESS_SECRET']

run Rack::URLMap.new('/' => ApplicationController, '/sidekiq' => Sidekiq::Web)
```