Stages are normal levels that you've come to know and love. Stage Mode is the least changed of the three Game States.
This article will explain changes that apply to all stage files regardless of what mode you're using, as Stage Mode is the base mode.

# Scenario.arc


## ScenarioData.bcsv
This BSCV remains mostly unchanged from vanilla SMG2. Here are a list of new features:
- The ability to add a new BCSV field called **PowerStarColor** (of type `Int32` / `0` / `LONG`) which lets you tell the game which colour a [Power Star](Power-Stars) should be. This field is optional, and if left out, all stars will use Color 0 (which is by default Yellow).
- The **PowerStarType** field no longer supports the type of "*Green*". Instead, use a type of "*Seeker*".
> *Note: You still need to use the object GreenStar in the level editor.*
- The **PowerStarType** field has a new type, "*Grand*". Use this to indicate Grand Stars.

A BCSV with this field added for you can be downloaded [here](Template-Files#ScenarioData).

## GalaxyInfo.bcsv
This BCSV has been completely re-written. Below is a table of fields and their purpose.

| Name | Data Type | Description |
| --- | :---: | --- |
| Type | STRING | Defines what type of entry this is.<br/>Valid types are: "Unlock", "TopNo", "Mode", "Mask", and "NoTicoCoin". |
| Param00Int | INT32 | If **Type** is "Unlock": The scenario this entry will unlock.<br/>If **Type** is "TopNo": The amount of stars that get put onto the top row of the Scenario Select. Max 4.<br/>If **Type** is "Mode": The Game State this galaxy uses. 0 = Stage Mode (Default), 1 = [Non-Stage Mode](Non-Stages), 2 = [Hubworld Mode](Hubworlds)<br/>If **Type** is "Mask": The Power Star ID of the star to use the [Power Star Mask](Power-Stars#Power-Star-Masks).<br/>If **Type** is "NoTicoCoin": Boolean, see [Comet Medals](Comet-Medals) for more information. Valid values are 0, and 1.<br/>If **Type** is "PageNumber": The default [AllStarList](AllStarList#setting-default-pages) to use. (Feature not in GLE-V2. See [Default AllStarList Pages](AllStarList#setting-default-pages) for more information) |
| Param00Str | STRING | Only used if **Type** is "Mask". The galaxy and scenario to use as the [Power Star Mask](Power-Stars#Power-Star-Masks).<br/>Example: `IslandFleetGalaxy 1`. (The space is important) |

> *Note: This BCSV supports full progress checks. Read [Progress Checking](Progress-Checking) for more information on what fields can be added.*

An empty template BCSV can be downloaded [here](Template-Files#GalaxyInfo).


# Map.arc

## ChangeSceneListInfo
This BCSV existed in all files in the original SMG2, but the GLE replaces the file with it's own version of it for use with the SceneChangeArea area object, and a few other locations.

| Name | Data Type | Description |
| --- | :---: | --- |
| GalaxyName | STRING | The internal name of the Galaxy to warp to.<br/>Example: `IslandFleetGalaxy` |
| ScenarioNo | INT32 | The scenario to warp to. **-1** will take you to the Scenario Select. |
| ZoneName | STRING | The name of the zone to spawn mario in.<br/>Leave blank for the main zone. |
| MarioNo | INT32 | The StartID to spawn mario at.<br/>**WARNING**: The game will crash with an SRR0 of `8045BFD4` (Alternatively, SRR0 is `00000000` as an ISI Exception, with the first LR Save value being `8045C338`) if the spawn point is invalid or missing! |
| Player | INT32 | The player to switch to.<br/>**-1** = Do not switch.<br/>**0** = Force change to Mario.<br/>**1** = Force change to Luigi.<br/>**2** = Switch (Mario changes to Luigi, and vise versa). |
| ResultPathId | INT16 | The value to set PathID -2 to.<br/>If you give an object Path ID -2, the value set will be the Path ID that -2 uses. |
| EntryPathId | INT16 | The value to set PathID -3 to.<br/>If you give an object Path ID -3, the value set will be the Path ID that -3 uses. |

An empty template BCSV can be downloaded [here](Template-Files#ChangeSceneListInfo).


## ScenarioSettings
This file contains scenario specific settings for a galaxy. This used to be contained inside `ObjectData/SystemDataTable.arc` and used to apply to the entire game, but this has been changed as of GLE-V2.

| Name | Data Type | Description |
| --- | :---: | --- |
| ScenarioNo | INT32 | The Scenario this row of settings applies to. Set to **-1** to make it apply to all scenarios (unless there's another entry with a specific scenario to override with). |

### Available Settings
Here is a list of settings and a description of what they do. Each setting is a BCSV Field (not BCSV Entry) with a Data Type of `BYTE`.<br/>
ON/OFF means that you use `0` for OFF, and `1` for ON.
| Setting | Type | Description |
| --- | --- | --- |
| NoStarChance | ON/OFF | If set, the star that belongs to that scenario won't change the music when spawning in. |
| PlayAttackMan | ON/OFF | If set, the game will know that the scenario should display the High Score on the Scenario Select. |
| ScoreAttack | ON/OFF | If set, the game will create an internal SceneObj for use with Score Attack missions. |
| RaceId | ID | The Race ID. Needs to be greater than 0 if you want to use it. |
| RaceTutorial | ON/OFF | If set, the Fluzzard Tutorial will work properly. |
| ManualPurpleCoin | ON/OFF | If set, the game will not automatically spawn a Power Star when you collect 100 purple coins. Use this if you want to have an NPC (Gearmo's are the only NPC that can do this) spawn the star. |
| NoStopClock | ON/OFF | If set, the timer during Comet missions will continue ticking down even after the star has spawned. This includes after collecting 100 purple coins! |
| NoPause | ON/OFF | If set, disables pausing completely. |
| NoPauseReturn | ON/OFF | If set, the "Return to Map" button will be replaced with "Save and Quit" |
| NoPauseExit | ON/OFF | If set, the pause menu will only display a "Back" button. |
| StoryLayout | ON/OFF | If set, the Storyboard Layout that was used in the vanilla game's prologue will appear. |

An empty template BCSV can be downloaded [here](Template-Files#ScenarioSettings).

## StageInfo
Re-written for GLE-V2, this file decides where to warp you in a few different cases.<br/>
This file is in every map file, but not required. If a Zone doesn't have one, the main Galaxy's will be used instead.

| Name | Data Type | Description |
| --- | :---: | --- |
| Type | STRING | See the [Available Warps](#Available-Warps) table below. |
| ScenarioNo | INT32 | The Scenario this row applies to.<br/>Set to **-1** to make it apply to all scenarios (unless there's another entry with a specific scenario to override with). |
| Param00Int | INT32 | Index into the [ChangeSceneListInfo](#ChangeSceneListInfo) file. |

### Available Warps

| Name | Trigger | Default Behaviour |
| --- | --- | --- |
| OnExit | Pressing "Return to Map" in the Pause Menu.<br/>Pressing "Back" in the Scenario Select. | Return you to the previous galaxy at the last spawn point you had (including respawn point). |
| OnDeath | Dying in any way. | Vanilla game behaviour - respawn Mario at the last checkpoint. |
| OnGameOver | Game Over-ing. | Will re-load the file at your last [Save Point](SavePointList). |
| OnStarGet | Getting any star. | Return you to the previous galaxy at the last spawn point you had (including respawn point). |
> *Note: OnStarGet will pick which entry to use based on which star you get. If you get Star 1, it will use the OnStarGet for star 1 (if applicable), and if you set Star 4, it will use OnStarGet for star 4 (if applicable).*

A pre-made BCSV with *OnExit* and *OnStarGet* can be found [Here](Template-Files#StageInfo).