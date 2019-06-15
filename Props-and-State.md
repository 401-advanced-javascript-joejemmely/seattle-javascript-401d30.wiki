## Props

Props (which stands for properties) are parameters that you can pass to a component

```javascript
function Greet({ name }) {
  return <div>Hi {name}!</div>;
}

<Greet name="joe" />;
```

### Props can be function

```javascript
function Clock({ currentTime }) {
  return <div>It is {}</div>;
}
```

## Function component

Also called functional or stateless component. As the name implies, they don't have state. They are static, once the component has been rendered, it's not possible to change its content.

```javascript
function Stateless() {
  return <div>I'm stateless</div>;
}

// the function above can also be written with arrow function
const Stateless => <div>I'm stateless</div>
```

## Class component

A class component is a React component defined using ES6 class. They can (but they don't have to) have a state. The state allows to make changes to the component and let React decide if the component should be re-rendered.

```javascript
class Greet extends React.Component {
  constructor(props) {
    super(props);
    this.state = { name: 'joe' };
  }
  render() {
    return <div>Hi {this.state.name}</div>;
  }
}

// Class component are called the same way as function component
<Greet />;
```

### `setState()`

Say we wanted to greet everybody who enters his/her name into a `<input>`

```javascript
class Greet extends React.Component {
  constructor(props) {
    super(props);
    this.state = { name: null };
  }

  handleChange = event => this.setState({ name: event.target.value });

  render() {
    return (
      <div>
        <div>Hi {this.state.name}</div>
        <input onChange={this.handleChange} />
      </div>
    );
  }
}
```
