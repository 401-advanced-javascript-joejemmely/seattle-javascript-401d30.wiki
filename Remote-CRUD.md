### Async Actions

Async functions that trigger sync actions

### Reducers

Since the triggered actions are sync functions, the reducers are the same as before

### redux-thunk

With a plain basic Redux store, you can only do simple synchronous updates by dispatching an action. Middleware extend the store's abilities, and let you write async logic that interacts with the store.

Thunks are the recommended middleware for basic Redux side effects logic, including complex synchronous logic that needs access to the store, and simple async logic like AJAX requests.

### react-jsonschema-form

A simple React component capable of building HTML forms out of a JSON schema and using Bootstrap semantics by default.
