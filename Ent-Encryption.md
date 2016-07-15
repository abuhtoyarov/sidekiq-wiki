Certain industries have strong regulation around personal data.  Private medical data, financial data, social security numbers, credit card numbers, all of these things are sensitive.  Sidekiq Enterprise supports transparent encryption of job arguments so job data at rest in Redis cannot be seen.

## Enable Encryption

In your initializer, activate the feature:

```ruby
Sidekiq::Enterprise::Crypto.enable(active_version: 1) do |version|
  # this block should return the key for the version N
  # every time you need to rotate the master key, you should bump
  # the active_version so it returns the new key for the new version.
  # You can store the key in a file, in an ENV variable or on a remote
  # keystore that is accessed upon startup.
end
```

You can can create a new random key in `irb` like so:

```ruby
require 'openssl'
File.open("/var/crypto/secret.1.key", "w") { |file| file.write(OpenSSL::Cipher.new("aes-256-cbc").random_key) }
```

## Configure your Secret Workers

Tell Sidekiq to keep a Worker's arguments private:

```ruby
class SecretWorker
  include Sidekiq::Worker
  sidekiq_options encrypt: true

  def perform(x, y, z)
  end
end
```

## Notes

* Encryption adds about 75 bytes to the size of arguments.  My MBP can perform about 70,000 enc/dec
  round trips per second.
* **ONLY** arguments are encrypted.  Any error message and backtrace will still be plaintext within a job.
* The unique jobs feature will not work on encrypted jobs, since all encrypted arguments are unique.  If a Worker has both `encrypt` and `unique_for` options, Sidekiq will raise an error.