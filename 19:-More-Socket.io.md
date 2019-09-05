## Namespaces
* Allows you to assign different endpoints or paths to your sockets.
   * Separation of concerns.
   * Minimizes number of TCP connections
* Default- io.sockets
* Custom
   * Use .of() function on the server side.
   * Connect on the client side.

### Rooms
* Sockets can join or leave channels that you define within a namespace.
* socket.join to subscribe
* .to().emit() to broadcast

### Remote connections
* You can emitting from outside your socket.io using:
   * socket.io-redis - require in to implement
   * socket.io-emitter - can emit messages from any other process to any channel