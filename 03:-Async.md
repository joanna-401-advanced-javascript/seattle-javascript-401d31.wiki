## Synchronous vs. Asynchronous
* Synchronous: Actions in programs happen one at a time. Some waiting and processor idling may occur. 
* Asynchronous: Allows the program to continue to run while an action is running to completion.

## Error-first callbacks
* Standard node.js callbacks
* Why? Continuation-Passing Style
* How it is defined:
   1. First argument is the error object
   2. Second argument is the successful response data

Source: http://fredkschott.com/post/2014/03/understanding-error-first-callbacks-in-node-js/

## Async function
* Syntax: `async function name(param){statements}`
* Runs the statements contained, but will pause if there is an `await` expression. It will then wait for the `Promise` contained in the statement to resolve, then will resume the async function.

Source: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/async_function

## Jest mocks
* Used in testing to replace dependencies that you may otherwise import, with something you can control.
   * e.g. `const mock = jest.fn();`
* Three types
   1. `jest.fn` - mock a function
      * Reassign a function to the mock function
   2. `jest.mock` - mock a module
      * Sets all module exports to the mock function
   3. `jest.spyOn` - spy or mock a function
      * Used when you want to keep the original implementation
