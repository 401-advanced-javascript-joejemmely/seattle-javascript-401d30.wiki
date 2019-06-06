# Socket.io - Namespaces and rooms

## Slack Analogy

| Queue Server |     | Slack      |
| :----------- | :-- | :--------- |
| Namespaces   | ->  | Workspaces |
| Rooms        | ->  | Channels   |

### Namespaces

#### default

`/` is the default namespace when using `io` or `io.socket`

#### Custom namespaces

Setup a custom namespace by calling `of()`

```javascript
const nsp = io.of('/my-namespace');
nsp.on('connection', function(socket) {
  console.log('someone connected');
});
nsp.emit('hi', 'everyone!');
```

### Rooms

Each namespace has its own rooms, think of them as the "channels" in Slack. You can `join()` and `leave()` them

#### Join

```javascript
io.on('connection', function(socket) {
  socket.join('some room');
});
```

```javascript
// io.to is the same as io.in
io.to('some room').emit('some event');
```

#### Default room

Each Socket in Socket.IO is identified by a random, unguessable, unique identifier Socket#id. For your convenience, each socket automatically joins a room identified by this id.

This makes it easy to broadcast messages to other sockets:

```javascript
io.on('connection', function(socket) {
  socket.on('say to someone', function(id, msg) {
    socket.broadcast.to(id).emit('my message', msg);
  });
});
```
