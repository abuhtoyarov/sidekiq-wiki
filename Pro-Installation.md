To install Sidekiq Pro, you'll get an email upon purchase with a `source` URL to use with Bundler.  Reference the sidekiq-pro gem in your Gemfile within that source block:

```ruby
source 'https://rubygems.org'

gem 'rails'
gem '...'

# The source 'block' form requires Bundler 1.7.12+
source 'YOUR_CUSTOM_URL' do
  gem 'sidekiq-pro'
end
```

Now run `bundle install` to install the Sidekiq Pro gem and use `bundle upgrade sidekiq-pro` when you want to upgrade.

Please remember that your Gemfile should remain private since that URL is tied to your account.