The Context API is the answer from the React team to the problem of state management (and sharing state between multiple components)

## How

```javascript
// Create a new context
const ThemeContext = React.createContext('light');

// Provider wrapper component
<ThemeContext.Provider value="dark">
</ThemeContext.Provider>

// Consumer component
<ThemeContext.Consumer>
{value => <div>Theme: {value}</div>}
</ThemeContext.consumer>


// Bind context to state in a class component
static contextType = ThemeContext;

// useContext() hook
const theme = useContext(ThemeContext)
```

## Alternatives

### Composition

For simple app, [component composition](https://reactjs.org/docs/composition-vs-inheritance.html) is often a simpler solution than context

### Redux

For very complex apps, Redux is a solid state management solution
