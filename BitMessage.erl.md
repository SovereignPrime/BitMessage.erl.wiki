# BitMessage.erl
BitMessage.erl is an Erlang bindings for [BitMessage](http://bitmessage.org) protocol. 
Current version of the library implements third version of the protocol.

## Exported functions
Main interface module of BitMessage.erl is `bitmessage`. 
It exports the fallowing functions:
1. send_message/4,5 Sends a message through bitmessage network
2. send_broadcast/4 Sends a broadcast message (future feature, not fully implemented yet)
3. subscribe_broadcast/1 Subscribes to broadcasts from a sender
 