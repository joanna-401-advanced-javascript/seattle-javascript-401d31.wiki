## HTTP

* What is HTTP? It is a stateless protocol that allows communication between hosts and clients via a request/response pair. It also supports network configurations.
* Default port for TCP/IP is 80.
* Request messages are sent via URL(Uniform Resource Locators).
* HTTP verbs/actions include:
   * GET - to fetch an existing resource
   * POST - to create a new resource
   * PUT - to update an existing resource
   * DELETE - to delete an existing resource
   * HEAD - retrieves server headers
   * TRACE - retrieving hops the request takes, for diagnostic purposes
   * OPTIONS - retrieve server capabilities
* Response status codes tell the client how to interpret the server response. These include:
   * 1xx - informational
   * 2xx - successful
   * 3xx - redirection: requires client to take additional action
   * 4xx - client error: e.g. 404 Not Found
   * 5xx - server error: e.g. 500 Internal Server Error
* Web Frameworks and Libraries
   * ExpressJS
   * Ruby on Rails
   * jQuery Ajax