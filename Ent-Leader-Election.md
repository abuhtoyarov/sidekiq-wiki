Sidekiq Enterprise will automatically elect a **leader** from the set of running processes, aka the "Senate".  The leader is extremely useful when you want to coordinate work across the entire cluster without duplication of effort.

## The Election Process

The first time a Sidekiq Enterprise process starts, it will check Redis for the current leader.  If the leader's info is current, the process will automatically configure itself as a follower.  If there's no leader information, the process will attempt a coup and elect itself leader.  Viva la revolución!

There's no need for Raft, Paxos or other fancy algorithms because there's no distributed consensus going on here: Redis determines who is leader.

Leaders renew and verify their leadership every 20 seconds.  Followers verify there is a leader every 60 seconds.  Followers are prepared to take over as leader during that verification check.  If the leader loses connectivity to Redis, its leadership will expire and a follower with connectivity will take over as leader.

Leader processes automatically "step down" when they exit, ensuring that another leader is elected promptly when deploying.

## Running Code on the Leader

You can start your own Celluloid actors within Sidekiq and use the Leader API to determine if your actor is running within the Leader process:


```ruby
# Define an Actor which does something within the Leader process only
# every 60 seconds.
class MyActor
  include Celluloid

  def start
    every(60, &method(:process))
  end

  def process
    return unless Sidekiq::Senate.leader?

    # I am the leader, do something!
  end
end

Sidekiq.configure_server do |config|
  config.on(:startup) do
    my = MyActor.new
    my.async.start
  end
end
```