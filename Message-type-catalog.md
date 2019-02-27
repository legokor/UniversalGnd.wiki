_**Note: this is in an early planning stage**_

UGND is structured around (JSON) message "packets" of certain types sent and received between the client, and its components reacting to these messages if their type concerns them. This page aims to catalog the message types UGND uses, and the data they should contain.

## Message types sent by the server (to the client)
_TBD_

It'd be nice if the message type names could go from general to specific. This way a widget could easily subscribe (via the `MessageDispatcher`) to all messages of a certain broad category. For example, there could be a `location` type, requiring some data attributes (`lat`, `lng`, ...) to be present in the message, and then more specific versions, defining more attributes would be named `location.balloon`, `location.drone`, etc. Then a widget could subscribe to `location` and get all subtypes in a generic way.

Another option is to structure the message hierarchy according to the projects, so that there is a `mam` tree, an `upra` tree, etc. with types like `upra.tlmpacket` and so on. The current implementation uses mostly message type names like this.

The third option could be somehow mixing the other two, or having code on the client "translate" packets incoming in the second format to the first. (This could be considered unnecessary code resulting from bad message hierarchy design, but it's something to think about.)

## Message types sent by the client (to the server)
_TBD_

Messages sent to the server are mostly for invoking commands and updating data, so a by-project hierarchy could work.
(But other approaches can be considered.)