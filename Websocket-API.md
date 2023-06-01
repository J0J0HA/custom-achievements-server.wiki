# Websocket API

## Error Codes

### `41XX` - Assert

| Error Code | Meaning |
| ---------- | ------- |
| `4100`     | Assertion failed |
| `4101`     | The server does not support the protocol version requested by the client |
| `4102`     | The client received a message from the server that it could not process. |

### `42XX` - Bad Request

| Error Code | Meaning |
| ---------- | ------- |
| `4201`     | Bad Request |
| `4201`     | No credentials recieved |
| `4202`     | User does not exist or is anonymous |

### `43XX` - Server Error

| Error Code | Meaning |
| ---------- | ------- |
| `4300`     | Server Error |

### `44XX` - Database Error

| Error Code | Meaning |
| ---------- | ------- |
| `4100`     | Database misconfigured |
| `4101`     | The database does not contain a `UserProfile` matching the `User`. |
