Follow these rules to improve your Sidekiq experience:

## 1. Make your messages small and simple

Sidekiq persists the arguments to `perform_async` to Redis.  I see a lot of people do this:

```ruby
quote = Quote.find(quote_id)
SomeWorker.perform_async(quote)
```

What you are doing here is serializing the entire Quote object.  What if your queue backs up and that quote object changes in the meantime?  **Don't save state to Sidekiq, save simple identifiers**  Look up the objects once you actually need them in the worker.

```ruby
SomeWorker.perform_async(quote_id)
```

## 2. Make your jobs idempotent and transactional

`Idempotency` means that your worker will safely process the same message twice.  For instance, with the error retry functionality, your message might be half-processed, throw an error, and then be re-processed over and over until it successfully completes.  Let's say you have a worker which voids a credit card transaction and emails the user to let them know the charge has been refunded:

```ruby
def perform(card_charge_id)
  charge = CardCharge.find(card_charge_id)
  charge.void_transaction
  Emailer.charge_refunded(charge).deliver
end
```

What happens when the email fails to render due to a bug?  Will the `void_transaction` method handle the case where a charge has already been refunded?  You can use a database transaction to ensure data changes are rolled back if there is an error or you can write your code to be resilient in the face of errors.  Just remember that Sidekiq will deliver your message **at least** once.