### React's `setState`
* UI of components with state is rendered based on the state
* setState is the only way to update state after initial state setup
   * Can contain object, which is the part of the state we want to update
   * Can also contain function, to update a state multiple times
   * React merges this with the existing state and only changes necessary parts
   * Also referred to as the reconciliation process
* Can also refer to the previous state when updating state, instead of using this.state
* Should be treated asynchonously, and state is often not changed immediately after calling setState

### Functional and Class Components
* Functional components
   * JavaScript functions
   * Accepts props
   * Returns React element
   * Easier to read and test
* Class components
   * Uses ES6 class syntax
   * Extends from React.Component