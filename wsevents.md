All events listed here have been subscribed to, and attempted triggered locally (on an Android device as "holroyMcpe"), and externally (on an iPad device as "molroy"). No tests, so far, has been done on realms.

## Local response
These events are _only_ triggered if done in the game client connection to the wsserver.
* [[wsevent-BookCopied]]
* [[wsevent-BookEdited]]
* [[wsevent-BlockPlaced]]
* [[wsevent-BlockBroken]]
* [[wsevent-ItemAcquired]]
* [[wsevent-ItemCrafted]]
* [[wsevent-ItemDropped]]
* [[wsevent-ItemEquipped]]
* [[wsevent-ItemNamed]] – Named using anvil
* [[wsevent-ItemUsed]]

## External response
* [[wsevent-PlayerMessage]] – Although the message is merely shown locally...

## No response?
These seems to generate no response when subscribed to:

* PlayerLeave, PlayerJoin – Joined and left from another device to multiplayer game
* AppPaused, AppResumed, AppSuspended – Not triggered locally
* BlockPlacedByCommand – Doing `/setblock` for `/fill` in either chat or by command block, didn't trigger this

## How to trigger these?

* BlockFound
* BookExported

## Events renamed in code (not tested)

These are based upon dialog with Discord/github user SupremeMortal who looked through some BDS-related code.

* DefaultGameTypeChanged -> WorldGameModeSet
* AppConfigurationChanged -> ConfigurationChanged
* BlockPlacedByCommand -> BlockPlaced
* CraftingSessionEnd -> CraftingSessionCompleted
* EntityDanced -> MobDanced
* EntityInteracted -> MobInteracted
* GameTypeChanged -> PlayerGameModeSet
* TradeComplete -> ItemTraded
