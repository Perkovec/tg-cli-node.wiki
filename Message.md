## Class: Message

### Instance Methods
#### `msg.send(message)`
- `message` String
```javascript
connection.on('message', msg => {
  msg.send('pong');
});
```
Send `message`.

#### `msg.forward(peer)`
- `peer` String
```javascript
connection.on('message', msg => {
  msg.forward(msg.to.print_name);
});
```
Forward current message to `peer`.

#### `msg.reply(message)`
- `message` String
```javascript
connection.on('message', msg => {
  msg.reply('pong');
});
```
Reply to current message with `message`.

#### `msg.deleteMsg()`
Delete current message.
```javascript
connection.on('message', msg => {
  msg.deleteMsg();
});
```

#### `msg.sendImage(path)`
- `path` String
```javascript
connection.on('message', msg => {
  msg.sendImage('telegram.png');
});
```
Send image from `path`.

#### `msg.sendDocument(path)`
- `path` String
```javascript
connection.on('message', msg => {
  msg.sendDocument('telegram.txt');
});
```
Send document from `path`.

### Instance Properties
- `service` String
- `event` String
- `reply_id` String
- `id` String
- `from` [Peer](https://github.com/Perkovec/tg-cli-node/wiki/Peer)
- `to` [Peer](https://github.com/Perkovec/tg-cli-node/wiki/Peer)
- `flags` Integer
- `out` Boolean
- `unread` Boolean
- `date` Integer
- `text` String
