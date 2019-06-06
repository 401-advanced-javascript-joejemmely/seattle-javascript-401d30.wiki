Event-driven programming is a programming paradigm in which the flow of the program is determined by events such as user actions (mouse clicks, key presses), sensor outputs, or messages from other programs or threads.

## EventEmitter

The node built-in eventEmitter works very similarly as the DOM eventListener. Its role is to emit and listen for events and run specific functions accordingly.

## Example

```javascript
// Require the built-in eventEmitter function
const EventEmitter = require('events').EventEmitter;

// Create a new instance of the EventEmitter object
const hotelLobby = new EventEmitter();

function newCustomer(name) {
  // take care of the new customer
  welcomeNewCustomer(name);
}

// Listen for new customer to arrive
hotelLobby.on('newCustomer', newCustomer);

// When new customers arrive, they ring the call bell to notify of their arrival
function onCallBellPressed(name) {
  hotelLobby.emit('newCustomer', name);
}
```
