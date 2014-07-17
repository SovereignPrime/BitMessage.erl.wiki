# send_broadcast/4

`send_broadcast(From, Subject, Text, Encoding)`

# Description

send_broadcast/4 sends a broadcast through bitmessage network using custom encoding.

Bitmessage protocol uses 0, 1 and 2 encodings (see [bitmesssage.org](http://bitmesssage.org)).

RISE adds 3 - 6 additional encodings for specific purpos.

# Arguments

1. `From` - bitmessage address of sender (binary)
2. `Subject` - message subject
3. `Text` - message body
4. `Encoding` - message encoding (see upper)

All arguments is treated as binaries.
