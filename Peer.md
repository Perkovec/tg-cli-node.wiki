## Class: Peer

### Instance Methods
#### `peer.send(message)`
- `message` String
```javascript
connection.on('message', msg => {
  msg.to.send('pong');
});
```
Send `message`.

#### `peer.forward(message_id)`
- `message_id` String
```javascript
connection.on('message', msg => {
  msg.to.forward(msg.id);
});
```
Forward current message by `message_id` to current peer.

#### `peer.sendImage(path)`
- `path` String
```javascript
connection.on('message', msg => {
  msg.to.sendImage('telegram.png');
});
```
Send image from `path`.

#### `peer.sendDocument(path)`
- `path` String
```javascript
connection.on('message', msg => {
  msg.to.sendDocument('telegram.txt');
});
```
Send document from `path`.

### Instance Properties
- `peer_id` Integer
- `id` String
- `phone` String
- `peer_type` String
- `flags` Integer
- `first_name` String
- `last_name` String
- `print_name` String
- `username` String
- `title` String
- `members_num` Integer
- `kicked_count` Integer
- `participants_count` Integer
- `admins_count` Integer