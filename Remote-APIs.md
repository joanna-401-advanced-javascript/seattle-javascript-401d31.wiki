### Async Actions with Redux
- Two moments in calling an asynchronous API:
   - Starting the call
   - Receive an answer or timeout
- Both of these moments require a change in the application state
- Send three kinds of actions for API request
   - Tell reducers request began
   - Tell reducers request finished successfully
   - Tell reducers that request failed

### Async Actions with Redux Thunk
- Middleware library that allows for asynchronous actions
- Calls action creations that return a function instead of an action object
- Receives store's dispatch method
   - Dispatches synchronous actions inside body of function
   - Does actions once asynchronous operations completed
- Thunk: programming concept which uses functions to delay the evaluation of an operation

### Async Rendering with React Suspense
- Allows you to render parts of app later when condition is met
- I.e. suspends rendering components while asynchronous data is being loaded
- Checks if value is cached. Renders if already cached. If not, throws an error.
