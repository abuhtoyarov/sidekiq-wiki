# Rails

if you are using Devise then in your `routes.rb` add

```ruby
require 'sidekiq/web'

authenticate :user, ->(user) { user.admin? } do
  mount Sidekiq::Web => '/sidekiq'
end
```