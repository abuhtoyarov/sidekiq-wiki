## Sidekiq Enterprise

Sidekiq Enterprise provides the ultimate in Sidekiq functionality, with features not available in Sidekiq or Sidekiq Pro.

### What is the license?

See [COMM-LICENSE](https://github.com/mperham/sidekiq/blob/master/COMM-LICENSE) in the root of the Sidekiq repo.

### How does Enterprise licensing work?

Every organization running Sidekiq Enterprise on its own servers must have a license, sold as an annual subscription.  The price is based on the number of worker threads running in production environment in processes using the Sidekiq Pro or Sidekiq Enterprise gems.  You can use Sidekiq Enterprise with any number of apps and processes and machines as long as their total worker thread count is <= the licensed amount.

### What happens if my subscription lapses?

You must have a subscription to run Sidekiq Enterprise.  After a one week grace period, you'll lose access to the gem server and priority support.  You won't get any more updates or bug fixes and 'bundle install' won't work anymore.

### How do I buy Sidekiq Enterprise?

Fill out the [quote form](https://enterprise.contribsys.com/quote.html) with your info.  A PDF quote will be emailed to you with the price.  Reply to that email with your purchase order or just "Sounds good" and I will send an invoice which can be paid with a credit card, ACH bank transfer or a paper check.

### Can I upgrade from Sidekiq Pro?

Yes!  Current subscribers can upgrade by requesting a quote as above.  **Please note that you are an existing Pro subscriber.**  I will add a one-time discount on your first invoice to reflect any remaining Pro subscription credit.  If you purchased Sidekiq Pro 6 months ago for $950, you'll get a $475 discount.

Enterprise customers also have access to Sidekiq Pro 2.x and greater so the upgrade is as simple as changing the Gemfile source URL.  Your application code does not need to change at all.

Customers who are still on Sidekiq Pro 1.x are urged to upgrade to Pro 2.x before upgrading to Enterprise.

You will lose access to the Pro gem repository two weeks after you gain access to the Enterprise gem repository so you do need to change your URL promptly.

### Can I distribute Sidekiq Enterprise to my customers?

Not with the standard license.  Like Sidekiq Pro, Sidekiq Enterprise has an Appliance license option which **does** allow you to distribute Sidekiq Enterprise.  The Appliance license is a flat $17,500/yr and allows each of your customers to run Sidekiq Enterprise with up to 250 threads **as part of your application only**.

## Sidekiq Pro

Sidekiq Pro is an extension which adds some nice features to Sidekiq.  Sidekiq is open source and free for all to use but unfortunately it takes a lot of my time to maintain and support.  With Sidekiq Pro you get really useful functionality while also ensuring Sidekiq will be supported for years to come.

### What is the license?

See [COMM-LICENSE](https://github.com/mperham/sidekiq/blob/master/COMM-LICENSE) in the root of the Sidekiq repo.

### How does Pro licensing work?

Every organization running Sidekiq Pro on its own servers must have a license.  There's no limit to the amount of servers or environments used by that org.

### Is there a trial version?

There's no free trial but I do offer a 14 day period with full refund if it does not work for you.

### What happens if my subscription lapses?

You must have a subscription to run Sidekiq Pro.  After a grace period, you'll lose access to the gem server and priority support.  You won't get any more updates or bug fixes and 'bundle install' won't work anymore.

### Can I get a discount?  Do you ever put it on sale?

I'm sure you're awesome but I prefer to keep things fair and simple: everyone pays the same price.  No discounts, no payment plans.

### Can you transfer a license?

Licenses are **not** transferrable to another company.  I will transfer the license from a user-specific email to a group email address (e.g. john_smith@example.com -> tech@example.com) but only for **the same domain**.  It is strongly recommended that you buy the license using a group email address so the license is not attached to any one employee's email address.

### How many licenses do I need to buy?

I offer two licensing schemes:

 * Organization license ($950/yr) - allows use on all servers and all sites run by one company/organization.
 * Appliance license ($9,500/yr) - allows a company/organization to embed and redistribute Sidekiq Pro within their products/appliances to an unlimited number of customers.

Here's some examples:

- GitHub runs \*.github.com.  They need only one Organization license; this covers **all** servers running all their own sites.
- GitHub sells a GitHub Enterprise appliance to large customers.  GitHub needs **either** (1) an Appliance license, or (2) a Organization license **for each customer**.  Because GitHub sells a product / virtual appliance which is installed and run locally by the customer, each customer must be licensed to run Sidekiq Pro.
- Pivotal Labs is a consultancy which builds websites on behalf of their clients.  Each client whose website uses Sidekiq Pro needs an Organization license because the customer is the one getting the benefit of Sidekiq Pro.

### What is the buying process?

Click the [Buy Now](http://sidekiq.org/products/pro) button and put in your info.  Your license will be associated with the email address you use.  You'll receive a confirmation email upon purchase which can be used as an invoice/receipt.

### Can I embed Sidekiq Pro in an appliance or product that I sell?

Yes, with an Appliance license.  This provides a license for all of your customers to use Sidekiq Pro as part of your product only.  The Embedded license price is **$9,500/yr**.

Email [support&#64;contribsys.com](support&#64;contribsys.com) if you wish to purchase an appliance license.

### Can I get a refund?

Yes, up to two weeks after purchase.  Let me know the reason and maybe I can help but either way it's not a problem.  Email [support&#64;contribsys.com](mailto:support&#64;contribsys.com).