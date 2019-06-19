## React Lifecycle

![React lifecylce](https://pbs.twimg.com/media/DZ-97vzW4AAbcZj.jpg:large)

## Children props

```javascript
function Greet(props) {
  return <div>Hi {props.children}!</div>;
}

// <div>Hi Joe</div>
<Greet>Joe</Greet>;
```

## Higher-order component (HOC)

```javascript
function withName(Wrapped, name) {
  return () => {
    return <Wrapped name={name} />;
  };
}

function Greet({ name }) {
  return <div>Hi {name}</div>;
}

const GreetJoe = withName(Greet, 'Joe');

// <div>Hi Joe</div>
<GreetJoe />;
```

## Render props

```javascript
function Person({ render }) {
  return <div>{render('Joe')}</div>;
}

// <div>Hi Joe</div>
<Person render={name => <div>Hi {name}</div>} />;
```
