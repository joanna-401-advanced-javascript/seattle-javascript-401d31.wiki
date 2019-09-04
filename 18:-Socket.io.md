## Socket.io
* Event-driven library that enables real-time, bi-directional, and full duplex communication between the client and web server. 
   * Real-time: Can be used for instant messaging, push notifications, collaboration, and online gaming.
* Works on every platform, browser, and device. 
* Built on top of WebSockets API and Node.js.
* One of the most powerful frameworks, and most depended-upon npm module.

### Key features
* Broadcasts to multiple sockets at a time.
* Upgrades to Websocket if needed.

### Reserved events
* Server-side include:
   * Connect, message, disconnect, reconnect, ping, join, leave
* Client-side include:
   * Connect, connect_error, connect_timeout, reconnect

### Broadcasting
* io.sockets.emit: method used to broadcast event to all clients
* socket.broadcast.emit: method used to broadcast event to all clients apart from the client that caused the event

### Namespaces
* Assign different endpoints or paths
* Minimizes the number of resources
* Separation of concerns, separates communication channels
* Created on the server side
* io.of: creates custom namespaces

### Difference between WebSocket and Socket.io
* Socket.io uses the WebSocket protocol to provide interface.
* WebSocket provides connection over TCP.
* WebSocket does not support broadcasting.
* WebSocket does not have fallback option.