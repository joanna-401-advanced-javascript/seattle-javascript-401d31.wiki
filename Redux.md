## Redux
- According to its docs: 'Redux is a predictable state container for JavaScript apps'.
- Redux store: holds state and keeps it intact
- Action: only way to change state is to emit an action, an object describing what happened
   - Structure: type and payload fields
- Reducer: takes action, returns new state

### Principles of Redux
- Single source of truth: One application state object is managed by one store
- Only way to change the state is to emit an action
- To specify how state is transformed by actions, write pure reducers