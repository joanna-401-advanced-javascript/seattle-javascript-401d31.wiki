## Event-Driven Programming
* Has a main loop that listens for event triggers
   * Calls associated event handler
* Event handler is a callback function.

### Event emitter
* Native to Node.js
* Imported through 'events' module. Use this to create a new object.
* Set a listener using 'on' method.
   * Allows functions to be attached to events emitted. 
* Trigger event using 'emit' method.
   * All functions are then called synchronously in order. 
* Remove listener using 'removeListener' or 'removeAllListeners'.
* Switch to asynchronous using 'setImmediate' or 'process.nextTick' methods.
