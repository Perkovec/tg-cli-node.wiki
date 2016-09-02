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

### `new TelegramAPI(configs)`
- `configs` Object
  - `telegram_cli_path` String - path to [tg-cli](https://github.com/vysheng/tg) 
  - `telegram_cli_socket_path` String - path for socket file
  - `server_publickey_path` String - path to server key (traditionally, in `tg/tg-server.pub`)