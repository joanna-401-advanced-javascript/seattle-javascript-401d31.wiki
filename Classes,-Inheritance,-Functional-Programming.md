## Inheritance
1. Delegation / Differential Inheritance
   * Object inheriting from delegate prototype gets reference to prototype
   * Preserves memory because only one copy of method
   * BUT not good for storing state
2. Concatenative Inheritance
   * Copies properties from one object. No reference between two.
3. Functional Inheritance
   * Uses function to enforce private state

Why you should use composition instead of class inheritance?
* Simpler
* More expressive
* More flexible

Source: https://medium.com/javascript-scene/3-different-kinds-of-prototypal-inheritance-es6-edition-32d777fa16c9

## Functional Programming
* Write programs by writing lots of functions: small functions, reusable functions, wrap everything in functions!
* Functor: stores a value, implements "map" method
   * Arrays are functors
   * Monads are also functors
* Currying: converts function that takes in more than one parameter to a function that takes a single parameter. All parameters must pass before it runs the function.

Source: https://www.freecodecamp.org/news/functional-programming-in-js-with-practical-examples-part-1-87c2b0dbc276/