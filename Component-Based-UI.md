## JSX

JSX is a syntax extension to JavaScript. It produces React 'element'.

The code below

```javascript
const element = <h1>Hello, world!</h1>;
```

Will be transpiled into

```javascript
const element = React.createElement('h1', null, 'Hello, world!');
```

### Why

JSX allows to combine rendering logic and UI logic

While using JSX is not mandatory for using React, it is very helpful to have a better overiew at how the UI is reacting base on the app logic. Hence the name React 💡

## So what?

Modular UI - aka components

In a traditionnal MVC architecture, the logic lives in one file, the markup in another file, and the CSS somewhere else. Re-using a component is tricky.

With React and other component based frameworks, everything lives in the same module. Components can therefore be developed independently and be re-used into other projects.
