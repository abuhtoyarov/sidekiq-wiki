### Update on Jul 15, 2018

New versions of devise_async doesn't support anything except ActiveJob which basically renders the gem useless since devise already allows you to override the method `send_devise_notifications`. This is how I (@mhenrixon) suggests you setup devise these days.

```ruby
# app/models/user.rb
class User < ApplicationRecord
  devise :database_authenticatable, :registerable,
         :recoverable, :rememberable, :trackable, :validatable,
         :confirmable, :lockable, :omniauthable

  def send_devise_notification(notification, *args)
    DeviseWorker.perform_async(devise_mailer, notification, id, *args)
  end
end


# app/workers/devise_worker.rb
class DeviseWorker
  include Sidekiq::Worker
  sidekiq_options queue: :mailer

  def perform(devise_mailer, method, user_id, *args)
    user = User.find(user_id)
    devise_mailer.safe_constantize.send(method, user, *args).deliver_now
  end
end
``` 

I find this approach simpler and more concise than meddling with initialisers and extra gems.

### Update on Sep 07, 2016(2016?)

When using **Devise** with **ActiveJob**, **devise-async** should not be applicable. You just need to follow the instructions [here for devise](https://github.com/plataformatec/devise#activejob-integration) and [here for sidekiq](https://github.com/mperham/sidekiq/wiki/Active-Job). Make sure that sidekiq is started with instruction to process the `mailers` queue because as per Sidekiq [here](https://github.com/mperham/sidekiq/wiki/Active-Job#action-mailer) 

> Mailers are queued in the queue `mailers`

-----------------

If you use the [devise](https://github.com/plataformatec/devise) gem to manage authentication, you may have noticed that it's not easy to make devise send emails using sidekiq's delay helper. Here are two options on how you can easily reroute devise mail through sidekiq without any monkeypatching.

## Use `devise-async`

Add the gem [devise-async](https://github.com/mhfs/devise-async/) to your Gemfile.  
Also see the Devise Wiki Page to this topic: [How To: Send devise emails in background (Resque, Sidekiq and Delayed::Job)](https://github.com/plataformatec/devise/wiki/How-To%3A-Send-devise-emails-in-background-%28Resque%2C-Sidekiq-and-Delayed%3A%3AJob%29)

```ruby
# Gemfile
gem "devise-async"
```

Include `Devise::Async::Model` to your Devise model when using Devise >= 2.1.1

```ruby
class User < ActiveRecord::Base
  devise :database_authenticatable, :confirmable, :async # etc ...
end
```

And finally enable DeviseAsync.

```ruby
# config/initializers/devise_async.rb
Devise::Async.setup do |config|
  config.enabled = true
end
```

## Do it yourself

First, configure Devise to use the new proxy class we are about to create instead of the real devise mailer.

```ruby
# config/initializers/devise.rb
Devise.setup do |config|
  # ...stuff here
  config.mailer = "DeviseBackgrounder"
  # ...more stuff here
end
```

Then, create a new file to hold the simple proxy class that will ensure devise mails get queued for sidekiq to send.

## For devise < 3.1
```ruby
# lib/devise_backgrounder.rb

# Mailer proxy to send devise emails in the background
class DeviseBackgrounder

  def self.confirmation_instructions(record, opts = {})
    new(:confirmation_instructions, record, opts)
  end

  def self.reset_password_instructions(record, opts = {})
    new(:reset_password_instructions, record, opts)
  end

  def self.unlock_instructions(record, opts = {})
    new(:unlock_instructions, record, opts)
  end
  
  def initialize(method, record, opts = {})
    @method, @record, @opts = method, record, opts
  end
  
  def deliver_later
    # You need to hardcode the class of the Devise mailer that you
    # actually want to use. The default is Devise::Mailer.
    Devise::Mailer.delay.send(@method, @record, @opts)
  end

end
```

## For devise >= 3.1

```ruby
# lib/devise_backgrounder.rb
 
# Mailer proxy to send devise emails in the background
class DeviseBackgrounder
 
  def self.confirmation_instructions(record, token, opts = {})
    new(:confirmation_instructions, record, token, opts)
  end
 
  def self.reset_password_instructions(record, token, opts = {})
    new(:reset_password_instructions, record, token, opts)
  end
 
  def self.unlock_instructions(record, token, opts = {})
    new(:unlock_instructions, record, token, opts)
  end
 
  def initialize(method, record, token, opts = {})
    @method, @record, @token, @opts = method, record, token, opts
  end
 
  def deliver_later
    # You need to hardcode the class of the Devise mailer that you
    # actually want to use. The default is Devise::Mailer.
    Devise::Mailer.delay.send(@method, @record, @token, @opts)
  end
 
end
```

Be sure to autoload the lib folder in your app
```ruby
# config/application.rb
  # ..
  config.autoload_paths += %W(#{config.root}/lib)
  # ..
```
That's it! Boot your app, and devise will send mail in the background. I had some trouble with my tests where the DeviseBackgrounder would choke on mocks, so I also added this line to my `spec_helper.rb`.

```ruby
Devise.mailer = Devise::Mailer
```

That removes the backgrounding proxy during tests, and made everything work again for me.