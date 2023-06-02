# Websocket API

## Error Codes

### `41XX`

| Error Code | Name | Meaning |
| ---------- | ---- | ------- |
| `4100`     | Assertion Failed | It could not be ensured the server and the client understand each other correctly. |
| `4101`     | Protocol Version Mismatch | The server does not support the protocol version requested by the client |
| `4102`     | Unknown Message | The client received a message from the server that it could not process. |
| `4103`     | Handshake Interrupted | The client sent a message while the server was still verifying account data. |
| `4103`     | Reconnect | The client reconnects. |

### `42XX`

| Error Code | Name | Meaning |
| ---------- | ---- | ------- |
| `4200`     | Bad Request |
| `4201`     | Missing Credentials | No login data was recieved by the server. |
| `4202`     | Unknown User | User does not exist or is anonymous |

### `43XX`

| Error Code | Name | Meaning |
| ---------- | ---- | ------- |
| `4300`     | Server Error | The server could not correctly process the request |

### `44XX`

| Error Code | Name | Meaning |
| ---------- | ---- | ------- |
| `4400`     | Database Misconfigured | A required record in the database is missing. |
| `4401`     | UserProfile Missing | The database does not contain a `UserProfile` matching the `User`. |
