## Express Routing
* Route Methods
   * Attached to app, can use HTTP methods
   * app.all() can be used to load middleware functions for all http request methods
* Route paths
   * Defines the endpoint where request can be made
   * Can use strings, or sometimes regex-like symbols such as ?, +. *, and ()
   * Can also have parameters, e.g. books/:bookId
* Route handlers
   * Can use middleware to handle part of the request if you remember to use next()
   * Also can just be a single callback function
* Response method
   * Used to send a response to the client and end the request-response cycle.
   * If not used, the request will be left hanging
   * Examples: res.send(), res.end(), res.json(), res.download()
* app.route() can be used to create chainable route handlers

## Express Router
* Has routing APIs like
   * .use
   * .get
   * .param
   * route
* express.Router can be used multiple times to define groups of routes
* Router is applied using app.use()