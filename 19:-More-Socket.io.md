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

### Emit
* socket.emit() - send to client
* socket.broadcast.emit() - send to all clients except sender
* io.to().emit() - send to all in room except sender
* io.in().emit() - send to all in room including sender
* io.of().to().emit() - send to specific room in namespace, including sender
* io.emit() - send to all connected clients

### Reserved events
* error
* connect
* disconnect
* disconnecting
* newListener
* removeListener
* ping
* pong