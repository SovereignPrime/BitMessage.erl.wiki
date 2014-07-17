# BitMessage.erl
BitMessage.erl is an Erlang bindings for [BitMessage](http://bitmessage.org) protocol. 
Current version of the library implements third version of the protocol.

## Exported functions
Main interface module of BitMessage.erl is `bitmessage`. 
It exports the fallowing functions:

1. [start_link/1](start_link.md) Starts bitmessage behaviour and registers callback module
2. [ send_message/4,5 ](send_message.md) Sends a message through bitmessage network
3. [ send_broadcast/4 ](send_broadcast.md) Sends a broadcast message (future feature, not fully implemented yet)
4. [ subscribe_broadcast/1 ](subscribe_broadcast.md) Subscribes to broadcasts from a sender
5. [ get_message/1 ](get_message.md) Returns a message from database by message id (hash)

## Behaviour callbacks

1. [ received/1 ](received.md) Is called when a message or a broadcast is received. The argument is message ID (hash)

In future I'm going to add more callbacks for different events.
