## Socket.io with React

### Setup

Scaffold an app with `npx create-react-app`

## Server

The server can be either a file in the root of the create-react-app folder, or ideally in a separate repository

```javascript
// example of server.js
const io = require('socket.io')();

io.on('connection', client => {
  client.on('subscribeToTimer', interval => {
    console.log('client is subscribing to timer with interval ', interval);
    setInterval(() => {
      client.emit('timer', new Date());
    }, interval);
  });
});

const port = 8000;
io.listen(port);
console.log('listening on port ', port);
```

## Client

When the client receives an event from the server, we want to update the state. React will **react** to state changes by re-rendering the component if needed,

### First we need to connect our client to the server

```javascript
// example of api.js
import openSocket from 'socket.io-client';
const socket = openSocket('http://localhost:8000');
function subscribeToTimer(cb) {
  socket.on('timer', timestamp => cb(null, timestamp));
  socket.emit('subscribeToTimer', 1000);
}
export { subscribeToTimer };
```

### Then, we want to update the state when new event are received

```javascript
// component that holds the state
constructor(props) {
  super(props);
  subscribeToTimer((err, timestamp) => this.setState({
    timestamp
  }));
}
```
