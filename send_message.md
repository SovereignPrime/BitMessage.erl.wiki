# send_message/4, 5

`send_message(From, To, Subject, Text)`
`send_message(From, To, Subject, Text, Encoding)`

# Description

send_message/4 calls send_message(From, To, Subject, Text, 2).

send_message/5 sends a message through bitmessage network using custom encoding.

Bitmessage protocol uses 0, 1 and 2 encodings (see [bitmesssage.org](http://bitmesssage.org)).

RISE adds 3 - 6 additional encodings for specific purpos.

# Arguments

`From` - bitmessage address of sender (binary)
`To` - bitmessage address of receiver (binary)
`Subject` - message subject
`Text` - message body

All arguments is treated as binaries.
