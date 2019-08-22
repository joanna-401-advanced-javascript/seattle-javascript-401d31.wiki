## Mongoose middleware
* Middleware are functions that are passed control during asynchronous function executions. They are also known as pre and post hooks.
* Mongoose has 4 types
   * Document middleware: 'this' refers to documents
   * Model middleware: 'this' refers to model
   * Aggregate middleware: 'this' refers to aggregation object
      * MyModel.aggregate()
   * Query middleware: 'this' refers to query
* Pre middleware: Can use a function to return a promise, instead of next()
   * Async/await
   * Can also use early return to stop the rest of the middleware from running
   * Uses: Atomizing model logic, complex validation, asynchronous defaults.
   * Errors: mongoose will pass error to callback. May also reject the returned promise.
* Post middleware: executed after hooked method and pre middleware is complete
   * Save() triggers validate(), so all validate hooks get called before save hooks
   * Has some naming issues, e.g. query and document both have remove()
* Error handling middleware
   * Executes when an error occurs. This helps makes errors more readable.
   * Also takes in 'error' parameter.
   * Can transform, but cannot remove the error.
* Synchronous hooks
   * Does not support promises or receive next().
   * Only init() hooks are synchronous.
   * Does not handle promise rejections. Will throw synchronous errors.