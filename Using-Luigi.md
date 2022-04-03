### Playing as Luigi

As of GLE-V2, you can now play as Luigi!

There are a couple of different ways to play as Luigi:
- Switch to Luigi by setting a [ChangeSceneListInfo](Stages#ChangeSceneListInfo) entry's player field entry to 1 (to force luigi) or 2 (to switch between bros).
- Start the game as Luigi by setting the "*Player*" value in [GameSettings.bcsv](Game-Settings) to "Luigi".

### Luigi as an NPC
Luigi can also be used as an NPC, however, the object `LuigiIntrusively` does not spawn. Use `LuigiTalkNpc` instead.<br/>As an added bonus, Luigi's messages can be registered to cutscenes now.

> *Note: LuigiTalkNpc needs a SW_APPEAR in order to spawn.*