Subscribe to `SlashCommandExecuted`.

## Example events
After doing `/summon wither`, just the `summon` is recorded.

```json
  {
    "body": {
      "eventName": "SlashCommandExecuted",
      "measurements": null,
      "properties": {
        "AccountType": 1,
        "ActiveSessionID": "e35225ff-be81-474d-9eb1-281581f343dd",
        "AppSessionID": "25750105-b8f8-4c32-936a-a5c52f115457",
        "Biome": 1,
        "Build": "1.8.0",
        "BuildPlat": 1,
        "Cheevos": false,
        "ClientId": "2d3a938c063842b084fd45b4cf7b95c2",
        "CommandName": "summon",
        "CurrentInput": 2,
        "CurrentNumPlayers": 1,
        "DeviceSessionId": "25750105-b8f8-4c32-936a-a5c52f115457",
        "Dim": 0,
        "ErrorCount": 0,
        "GlobalMultiplayerCorrelationId": "90e043c8-5873-4366-b8b0-9e047a1c7bab",
        "Mode": 1,
        "MultiplayerCorrelationId": "3b1f1486-940e-63de-8627-3f7504a1a443",
        "NetworkType": 0,
        "Plat": "Android 5.1",
        "PlayerGameMode": 1,
        "SchemaCommitHash": "19b6ec0744c3c83a00ecbd840f48cb080c7bc64d",
        "Seq": 56,
        "ServerId": "raknet:10613101900700553589",
        "SuccessCount": 1,
        "Treatments": "mc-rp-bonuscoindef:mc-perf-plat-12-20:mc-perf-plat-1-20:mc-perf-plat-2-20:mc-perf-plat-4-20:mc-perf-plat-7-20:mc-perf-plat-13-20:mc-rp-glf-r7-a",
        "UserId": "2535469580316261",
        "WorldSessionId": "1374c102-bf84-4fcf-951e-568fe5b5798f",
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