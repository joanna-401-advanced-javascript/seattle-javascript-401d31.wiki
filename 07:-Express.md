## Express
* Routing and middleware web framework.
* Middleware: has access to request and response objects, as well as the next function in the cycle. Happens before final request handler is made. 

### Middleware can do the following tasks:
* Execute code
* Make changes to request and response objects
* End the request-response cycle
* Call the next middleware function in the stack

### Types of middleware
* Application-level: bound to an instance of the app object
* Router-level: bound to an instance of express
* Error-handling: has 4 arguments (err, req, res, next)
* Built-in: .static, .json, .urlencoded
* Third-party: can use third-party to add functionality to express apps

Sources:
* https://expressjs.com/en/guide/using-middleware.html
* https://www.tutorialspoint.com/expressjs/expressjs_middleware.htm
* https://www.youtube.com/watch?v=9HOem0amlyg