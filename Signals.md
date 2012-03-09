Sidekiq uses several signals to control its lifecycle.

# USR1

USR1 tells Sidekiq it will be shutting down at some point in the near future.  It will stop accepting new work but continue working on current messages.

# TERM

TERM signals that Sidekiq should shut down within the `-t` timeout option.  Any workers that do not finish within the timeout are forcefully terminated and their messages enqueued in Redis so the messages can be processed when Sidekiq is restarted.

# Capistrano

The capistrano integration sends USR1 at the very start of the deploy and sends TERM at the end of the deploy in order to give the maximum amount of time for Sidekiq workers to finish their work.