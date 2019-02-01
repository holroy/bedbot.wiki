To send a command like `/say hello`, use the following:

```js
{
  "header": {
    "requestId": "37318d40-4690-4fab-aea4-232659697d26",
    "messagePurpose": "commandRequest",
    "version": 1,
    "messageType": "commandRequest"
  },
  "body": {
    "origin": {
      "type": "player"
    },
    "version": 1,
    "commandLine": "say hello"
  }
}
```

Which typically will trigger a response like:
```js
{
  "body": {
    "message": "hello",
    "statusCode": 0
  },
  "header": {
    "messagePurpose": "commandResponse",
    "requestId": "37318d40-4690-4fab-aea4-232659697d26",
    "version": 1
  }
}
```

Notice how the `uuid` from the _commandRequest_ is copied back into the _requestId_ of the _commandResponse_.