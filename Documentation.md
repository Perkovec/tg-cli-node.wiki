Classes:
- [TelegramAPI](#class-telegramapi)
- [Connection](#class-connection)
- [Message](#class-message)
- [Peer](#class-peer)

## TelegramAPI
> Init tg-cli wrapper.

```javascript
const TelegramAPI = require('tg-cli-node');
const config = require('./config');

// create tg-cli-node instance with configs 
const Client = new TelegramAPI(config);

// spawn tg-cli process and connect to socket
Client.connect(connection => {
  connection.on('message', msg => {
    if (msg.text === 'ping') {
      msg.reply('pong')
    }
  });

  connection.on('error', e => {
    console.log('Error from Telegram API:', e);
  });

  connection.on('disconnect', () => {
    console.log('Disconnected from Telegram API');
  });
});
```

## Class: TelegramAPI
It creates a new `TelegramAPI` with `configs`.

```javascript
const path = require('path');
const TelegramAPI = require('tg-cli-node');

const Client = new TelegramAPI({
  telegram_cli_path: path.join(__dirname, 'tg/bin/telegram-cli'),
  telegram_cli_socket_path: path.join(__dirname, 'socket'),
  server_publickey_path: path.join(__dirname, 'tg/tg-server.pub')
});
```

### `new TelegramAPI(configs)`
- `configs` Object
  - `telegram_cli_path` String - path to [tg-cli](https://github.com/vysheng/tg) 
  - `telegram_cli_socket_path` String - path for socket file
  - `server_publickey_path` String - path to server key (traditionally, in `tg/tg-server.pub`)

### Instance Methods
#### `client.connect(callback)`
- `callback` Function - called after connecting to `tg-cli` process with [`Connection`](#class-connection) argument.

Spawn `tg-cli` process and connect to him by socket.

## Class: Connection
```javascript
Client.connect(connection => {
  connection.on('message', msg => {
    if (msg.text === 'ping') {
      msg.reply('pong') // or connection.reply(msg.id, 'pong')
    }
  });

  connection.on('error', e => {
    console.log('Error from Telegram API:', e);
  });

  connection.on('disconnect', () => {
    console.log('Disconnected from Telegram API');
  });
});
```
### Instance Methods
#### `connection.send(peer, message)`
- `peer` String
- `message` String

Send `message` to `peer`.

#### `connection.reply(reply_id, message)`
- `reply_id` String
- `message` String

Reply to message by id with `message`.

#### `connection.deleteMsg(message_id)`
- `message_id` String

Delete message by `message_id`.

#### `connection.sendImage(peer, path)`
- `peer` String
- `path` String

Send image from `path` to `peer`.

#### `connection.sendDocument(peer, path)`
- `peer` String
- `path` String

Send document from `path` to `peer`.

### Instance Events
#### Event: 'message'
Returns:
- `message` [Message](#class-message)

#### Event: 'disconnect'
Emitted when `Connection` close connection with `tg-cli` process.

#### Event: 'error'
Returns:
- 'error' Object

Emitted when handled error.

## Class: Message

### Instance Methods
#### `msg.send(message)`
- `message` String

Send `message`.

#### `msg.reply(message)`
- `message` String

Reply to current message with `message`.

#### `msg.deleteMsg()`
Delete current message.

#### `msg.sendImage(path)`
- `path` String

Send image from `path`.

#### `msg.sendDocument(path)`
- `path` String

Send document from `path`.

### Instance Properties
- `service` String
- `event` String
- `reply_id` String
- `id` String
- `from` [Peer](#class-peer)
- `to` [Peer](#class-peer)
- `flags` Integer
- `out` Boolean
- `unread` Boolean
- `date` Integer
- `text` String

## Class: Peer

### Instance Methods
#### `peer.send(message)`
- `message` String

Send `message`.

#### `peer.sendImage(path)`
- `path` String

Send image from `path`.

#### `peer.sendDocument(path)`
- `path` String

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
