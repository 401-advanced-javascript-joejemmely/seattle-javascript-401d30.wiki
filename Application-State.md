## Redux

### Three Principles

1. Single source of truth
2. State is read-only
3. Changes are made with pure functions

### Actions

Actions are payloads of information that send data from your application to your store. They are the only source of information for the store. You send them to the store using store.dispatch().

### Reducers

Reducers specify how the application's state changes in response to actions sent to the store. Remember that actions only describe what happened, but don't describe how the application's state changes.

## Testing actions

Since reducers are just functions, they can be tested as follow:

```javascript
test('Initial State', () => {
  expect(personReducer(undefined, { type: 'NULL', payload: null })).toEqual({
    name: 'Jon Snow'
  });
});
```
