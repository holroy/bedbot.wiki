In an attempt to identify various IDs, a test was conducted with two devices, two Xbox Live Accounts (and signed out variants) and the display of the following ID's from the [[wsevent-PlayerMessage]]: `ActiveSessionId`, `AppSessionId`, `ClientId`, `DeviceSessionId`, `GlobalMultiplayerCorrelationId`, `MultiplayerCorrelationId`, `ServerId`, `UserId` and `WorldSessionId`.

## Constant IDs
Out of these the only constant IDs seems to be the `ClientId` linked to the device, and the `UserId` linked to a logged in Xbox Live Account. All the rest seems to change every now and then. The `AppSessionId` stayed equal to the `DeviceSessionId` (although the actual value changed every now and then).

## Cross-device findings
Since these are multiplayer tests were executed connecting to the other device, and this revealed that the `MultiplayerCorrelationId` and `ServerId` is _local_ to the device hosting the game. The `GlobalMultiplayerCorrelationId` stayed the same for a given game.

## Cross-world/game findings
When a Web Socket server connection has been made, it stays alive (and gets reconnected automatically) within the same Minecraft session on that device. This also carries over to a non-command enabled world where you otherwise wouldn't be able to connect to the server!

Changing the world on a device did change the `GlobalMultiplayerCorrelationId`, but at least in a few cases the `MultiplayerCorrelationId` stayed the same. Not sure when the various session IDs changes, but they do change, as well as the `ServerId`. I'm assuming they're constant within one of the sessions, but not sure which session governs the other IDs.

## Signed out
Not surprisingly the `UserId` disappeared when the player was not signed id. The connection to the game stayed alive though.

## Type of IDs
In most cases the IDs are uuid's, with the exception of `ServerId` and `UserId`. The `ServerId` is typically: `raknet:<some number>`, and the `UserId` is just a number.