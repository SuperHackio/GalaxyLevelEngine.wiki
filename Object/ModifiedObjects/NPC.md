NPCs in GLE have been greatly overhauled to include more flexability and functionality. This page details all of the "Non NPC Specific" changes.

## MBST
GLE has not changed anything with the MSBT files. These work as normal

## MSBF

> *Note: This MSBF section only applies to GLE-V3 and up*

As of GLE-V3, most NPC characters now use Global functionality for their MSBF functions. The values that are in the tables in this section belong in the 2 byte Parameter field of the respective nodes.

### Branches
These MSBF nodes are used to check if certain conditions have been met. The table below details each option that the GLE's Global Branch Function provides:

| Name | Value | Description |
| --- | :---: | --- |
| DEFAULT | 0x0___ | If chosen, this branch will always default to FALSE, **EXCEPT** when the specific NPC object overrides it with it's own unique functionality. (See the [Affected NPCs](#Affected-NPCs) table) |
| COIN | 0x1VVV | If chosen, this branch will check your current coin count (your stocked coins if you are in a hubworld).<br/>Returns TRUE if you have the exact amount or more.<br/>Replace VVV with the number of coins the player needs. |
| PURPLECOIN | 0x2VVV | If chosen, this branch will check your current purple coin count.<br/>Returns TRUE if you have the exact amount or more.<br/>Replace VVV with the number of purple coins the player needs. |
| STARPIECE | 0x3VVV | If chosen, this branch will check your current starbit count (your stocked starbits if you are in a hubworld).<br/>Returns TRUE if you have the exact amount or more.<br/>Replace VVV with the number of starbits the player needs. |
| HEALTH | 0x4VVV | If chosen, this branch will check your current health.<br/>Returns TRUE if you have the exact amount or more.<br/>Replace VVV with the amount of health the player needs. |
| STARS | 0x5VVV | If chosen, this branch will check your current star count.<br/>Returns TRUE if you have the exact amount or more.<br/>Replace VVV with the number of stars the player needs. |
| ELEMENT | 0x6VVV | If chosen, this branch will check your current Element Mode (aka Powerup).<br/>Returns TRUE if you have the requested Element Mode.<br/>Replace VVV with the Element Mode to check for. |
| PROGRESS | 0x7VVV | If chosen, this branch will do a [Progress Check]() using the same BCSV that [ScenarioSwitch]() uses (reused for Memory reasons).<br/>Returns TRUE if the Progress Check was successful.<br/>Replace VVV with the BCSV entry index to use. |
| RESERVED | 0x8___ | Reserved.<br/>Returns TRUE. |
| RESERVED | 0x9___ | Reserved.<br/>Returns TRUE. |
| RESERVED | 0xA___ | Reserved.<br/>Returns TRUE. |
| RESERVED | 0xB___ | Reserved.<br/>Returns TRUE. |
| RESERVED | 0xC___ | Reserved.<br/>Returns TRUE. |
| RESERVED | 0xD___ | Reserved.<br/>Returns TRUE. |
| RESERVED | 0xE___ | Reserved.<br/>Returns TRUE. |
| HOOK | 0xFCCC| If chosen, this branch will always default to TRUE, **EXCEPT** when external code has hooked into this.<br/>Replace CCC with whatever value the hooked code expects.<br/>You may want to use the first C as a "function type" and the other 2 C's as a "function parameter" in the external code. |

### Events
These MSBF nodes are used to perform actions. The table below details each option that the GLE's Global Event Function provides:

| Name | Value | Description |
| --- | :---: | --- |
| DEFAULT | 0x0___ | If chosen, this event will always auto-complete itself right away, **EXCEPT** when the specific NPC object overrides it with it's own unique functionality. (See the [Affected NPCs](#Affected-NPCs) table) |
| TAKEOUTSTAR | 0x1000 | If chosen, the caller will attempt to spawn a Power Star. If the caller does not have a TakeOutStar in it's memory, then this event will auto-complete itself right away.<br/>*Note: The TakeOutStar variable must be within 0x160 and 0x260 in the object memory.* |
| MESSAGEPARAM | 0x200V | If chosen, this event will replace an upcoming message parameter with the requested value. Replace V with one of the following:<br/>0 = Star Count<br/>1 = Starbit Count<br/>2 = Coin Count<br/>3 = Purple Coin Count<br/>4 = Current Score. (requires a valid score) |
| FORCEKILLGROUNDRACE | 0x3000 | If chosen, kills the player the same way losing a minigame would. |
| SCENERESTART | 0x4000 | If chosen, the current stage will be restarted. |
| SCENECHANGE | 0x5VVV | If chosen, the Main Zone's ChangeSceneListInfo is accessed and the stage is changed.<br/>Replace VVV with the BCSV index. |
| ADDCOIN | 0x6VVV | If chosen, forces the player to collect the provided number of coins.<br/>Replace VVV with the number of coins. |
| ADDSTARPIECE | 0x7VVV | If chosen, forces the player to collect the provided number of starbits.<br/>Replace VVV with the number of starbits. |
| REMOVECOIN | 0x8VVV | If chosen, removes coins from the player. Note that this does NOT ensure that the player has the requested number of coins.<br/>Replace VVV with the number of coins. |
| REMOVESTARPIECE | 0x9VVV | If chosen, removes starbits from the player. Note that this does NOT ensure that the player has the requested number of starbits.<br/>Replace VVV with the number of starbits. |
| NPCINFORMATION | 0xA00V | Use this if you intend to have an informational box appear.<br/>Replace V with one of the following:<br/>0 = Start the information internal nerve<br/>1 = Wait for the internal nerve to finish. |
| RESERVED | 0xB___ | Reserved.<br/>Finishes immidiately. |
| RESERVED | 0xC___ | Reserved.<br/>Finishes immidiately. |
| RESERVED | 0xD___ | Reserved.<br/>Finishes immidiately. |
| RESERVED | 0xE___ | Reserved.<br/>Finishes immidiately. |
| HOOK | 0xFCCC| If chosen, this event will always auto-complete itself right away, **EXCEPT** when external code has hooked into this.<br/>Replace CCC with whatever value the hooked code expects.<br/>You may want to use the first C as a "function type" and the other 2 C's as a "function parameter" in the external code. |

### Animations

### Affected NPCs

## Other Changes
