## Subscribe event
```js
    ws.send(JSON.stringify({
      header: {
        requestId: uuid(),
        messagePurpose: "subscribe",
        version: 1,
        messageType: "commandRequest"
      },
      body: {
        eventName: "PlayerMessage"
      }
    }));
```
## Response

This is the response after typing "Heisann!" in the chat window within Minecraft.


```js
  {
    "body": {
      "eventName": "PlayerMessage",
      "measurements": null,
      "properties": {
        "AccountType": 1,
        "ActiveSessionID": "aef904ba-30fb-4b59-8bb9-49d7117aa812",
        "AppSessionID": "b0452258-1ec7-406d-bf5e-8c5e2b7f6844",
        "Biome": 6,
        "Build": "1.7.0",
        "BuildPlat": 1,
        "Cheevos": false,
        "ClientId": "2d3a938c063842b084fd45b4cf7b95c2",
        "CurrentInput": 2,
        "CurrentNumPlayers": 1,
        "DeviceSessionId": "b0452258-1ec7-406d-bf5e-8c5e2b7f6844",
        "Dim": 0,
        "GlobalMultiplayerCorrelationId": "0d3d78a1-4d5d-4c5a-8345-184c62688211",
        "Message": "Heisann!",
        "MessageType": "chat",
        "Mode": 1,
        "MultiplayerCorrelationId": "2d0e98c2-1c6e-b262-1d6d-43fe4e45ca76",
        "NetworkType": 0,
        "Plat": "Android 5.1",
        "PlayerGameMode": 1,
        "SchemaCommitHash": "5cf253bf6782ba3ae8afd582b49fc6a6ddc464ef",
        "Sender": "holroyMcpe",
        "Seq": 44,
        "ServerId": "raknet:11729335654799074723",
        "Treatments": "mc-rp-xbltomsa:mc-perf-plat-12-20:mc-perf-plat-1-20:mc-perf-plat-2-20:mc-perf-plat-4-20:mc-perf-plat-7-20:mc-perf-plat-13-20:mc-rp-glf-r7-a",
        "UserId": "2535469580316261",
        "locale": "nb_NO",
        "vrMode": false
      }
    },
    "header": {
      "messagePurpose": "event",
      "requestId": "00000000-0000-0000-0000-000000000000",
      "version": 1
    }
  }
```