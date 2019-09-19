## React Concepts You Should Know
### Component Lifecycle
- Mounting
   - `constructor` runs to initialize component state
   - Runs `getDerivedStateFromProps` (limited use)
   - `render` returns JSX. React mounts onto DOM
   - `componentDidMount` runs, can do asynchronous calls or manipulate DOM
- Updating: Triggered every time state or props change
   - `getDerivedStateFromProps` is called
   - `shouldComponentUpdate` runs, compares old props and state with new props and state. If false, update ends
   - If should update, `getSnapshotBeforeUpdate` runs. Can now make async calls or manipulate DOM
- Unmounting
   - `componentWillUnmount` runs before removing component from DOM
- Other methods
   - `forceUpdate` directly causes re-render
   - `getDerivedStateFromError` allows you to update state to reflect error that occurred

### Higher-Order Components
- Definition: 'a function that takes a component and returns a new component'
- E.g. good for authorization as all authentication logic can go in one component

### React State and `setState()`
- The only way to change state is to use `setState()`
   - Async
   - Can take a callback function
   - Can pass in a function to get static copy of state instead of `this.state`, and also queues `setState` to run in order

### React Context
- Global state for components
   - Allows you to share data without having to use props
- Create context object
   - `React.createContext()`
   - `MyClass.contextType = MyContext`
