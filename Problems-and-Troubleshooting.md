Sidekiq is multithreaded so your Workers must be thread-safe.

## Thread-safe libraries

Most popular Rubygems are thread-safe in my experience.  A few exceptions to this rule:

* Many mongo drivers/ODMs
* right_aws
* aws-sdk

## Writing thread-safe code

Well-factored code is typically thread-safe without any changes.  Always prefer instance variables and methods to class variables and methods, for instance.

Any other tips or notes?  Please add it to this page.