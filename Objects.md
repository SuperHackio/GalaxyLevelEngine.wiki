This page holds information on changes to existing objects, and details any new objects the Galaxy Level Engine includes.

# New Objects
This section details new objects added to the game with the Galaxy Level Engine

## ScenarioSwitch
This object is the most complex out of all the new ones.<br/>
This object has two different states: *Activated* and *Deactivated*. Which state the object goes into is determined before the level starts.<br/>
Instances of this object are single use only, but get re-triggered upon loading any map (including reloading the current map).
> *Note: **THE ORDER THAT YOU PLACE THESE SWITCHES MATTERS** if you want to chain them together. In a Level Editor, all objects are stored in a list or tree, and when the game loads your map file, it reads that list/tree from the top down, meaning that ScenarioSwitch instances higher in the list/tree get activated first. A very useful functionality if you set it up correctly.*

This object requires that a galaxy have a `ZoneInfo.arc` with a `ScenarioSwitch.bcsv` file inside the `csv` folder on the archive root. If it is not present, the game will either Crash or Freeze.

| Property | Name | Description |
| :---: | --- | --- |
| Obj_Arg0 | Check Index | The index inside `ZoneInfo.arc/Stage/csv/ScenarioSwitch.bcsv` to use for checking game progress.<br/>For more information, see [Progress Checking](Progress-Checking). |
| Obj_Arg1 | No *Deactivated* state | If set, the *Deactivated* state is not triggered.<br/>**-1** = Use *Deactivated* state. (Default)<br/>**0** = Disable *Deactivated* state. |
| SW_A | Switch A | Optional. The switch to turn ON when the check passes, or OFF if it fails (and Obj_Arg1 is not set). |
| SW_B | Switch B | Optional. The switch to turn OFF when the check passes, or ON if it fails (and Obj_Arg1 is not set). |

### Activated State
The *Activated* state will occur if the check succeeds.<br/>
**SW_A** is turned ON.<br/>
**SW_B** is turned OFF.
> *Note: When **SW_B** turns off, it *actually* turns it off. It doesn't just "do nothing". If it is already on, it will be turned off again.*

### Deactivated State
If not disabled by **Obj_Arg1**, the *deactivated* state will occur if the check fails.<br/>
**SW_A** is turned OFF.<br/>
**SW_B** is turned ON.
> *Note: When **SW_A** turns off, it *actually* turns it off. It doesn't just "do nothing". If it is already on, it will be turned off again.*

## DemoSwitch
Does literally nothing... on it's own, that is...<br/>
This object is for you to use during Cutscenes (aka Demos) so that you can activate switches.<br/>
Maybe the most basic of the new objects.

## MiniComet
This is purely to let users have a demo object that can be used to tell the player that comets have been unlocked.<br/>
Has no collision, no Obj Args, etc. You can likely change the model and animations that go with it yourself.

## RestartArea
This area was actually somewhat ported from SMG. It's essentially just an area that acts as an invisible checkpoint.

| Property | Name | Description |
| :---: | --- | --- |
| Obj_Arg0 | Respawn ID | The Start ID to respawn Mario at. Local to the zone it's placed in. |

## GalaxyInfoArea
This area will display a galaxy's info banner. This layout used to be used for the worldmap, but is now delegated to an area.<br/>
Also has functionality for displaying a message when a galaxy is locked (based on the same conditions defined by the index. See below.)

| Property | Name | Description |
| :---: | --- | --- |
| Obj_Arg0 | Index | The index into the [GalaxyOrderList](All-Star-List#GalaxyOrderList) to reference. **Required**<br/>The entry will determine if the banner shows up or if it needs to display a special locked galaxy message. The default message is "You need X Power Stars" (Where X is replaced with the **PowerStarNum**). You can override this message by adding a MSBT label in `LocalizeData/<Language>/MessageData/SystemMessage.arc/SystemMessage/GalaxyName.msbt`. The format of the label for locked galaxies is `GalaxyName_UnknownGalaxy_<GalaxyName>`. For example, `GalaxyName_UnknownGalaxy_IslandFleetGalaxy`. The default messages are: `GalaxyName_1UnknownGalaxy` (You need 1 Star) and `GalaxyName_UnknownGalaxy` (You need X Stars). |

---

# Modified Objects

## PowerStar, GreenStar, & GrandStar
See [Power Stars](Power-Stars).

## BenefitItemObj
Edited this to restore the ability for 1-UP mushrooms to move along paths. Nintendo tried to remove it, but left all the code for it intact. Nice!

## EarthenPipe
Very minor fix to update the colour of the pipe before the [Hubworld Events](Hubworlds#Events) begin.

## MameMuimuiScorer
Four new Obj Args were added to allow further customization of Ice Skating minigames. There is also a new BCSV file called `RemapList.bcsv`. The `Sequence.bcsv` file has also been updated!

| Property | Name | Description |
| :---: | --- | --- |
| Obj_Arg0 | Target Score | The score the player has to beat in order to complete the minigame.<br/>Default: 500 |
| Obj_Arg1 | Time Limit | The time limit (in seconds) that the player has left to complete the challenge. This timer can optionally be cancelled after all available sequences have been used.<br/>Default: 40 |
| Obj_Arg2 | Level | Indicates which file in ObjectData to use. For example, set this to 1 to use `ObjectData/MameMuimuiScorerLv1.arc`, set to 2 to use `ObjectData/MameMuimuiScorerLv2.arc`, etc. **Required**<br/>This setting lets you have more than just 2 unique sets of Gummit sequences. |
| Obj_Arg7 | PowerStarID | The Power Star Id that this object belongs to. **Required**.<br/>This setting allows multiple ice skating challenges in the same galaxy. |

A GLE ready `MameMuimuiScorerLv1.arc` is available for download. [Click Here](https://github.com/SuperHackio/404) to download it. (Link will work after GLE-V2 releases.)

### PositionList.bcsv
This BCSV is unchanged from the game and contains positions for gummits to spawn.
> *Note: These positions are **RELATIVE** to the object's location in the zone*

### Sequence.bcsv
GLE-V2 added a new field to this BCSV called **Time**. This field defines how long the Gummit sequence will stay out for before changing. If the player defeats all non-spiky Gummits before this timer runs out, the current sequence ends prematurely, and the next one starts.<br/>The very last BCSV entry has a different use for this field, however. It can be one of two options:
1. Define which BCSV Entry to loop back to
2. Be set to **-1** so the minigame ends early.

### RemapList.bcsv
This list was hardcoded in the vanilla game. It basically defines how to randomize the positions of the Gummits. The BCSV Field is a repeatable field, with the name format of **Pattern%d**, starting at **Pattern1**, then going **Pattern2**. etc. The more you add, the more variations the game will pick. The amount of BCSV Entries should be equal to the amount of Gummit positions, and the value in each cell is the position index to remap to.

## PlayAttackMan
No longer requires a PowerStarAppearObj in order to function.

## PichanRacer
Colour 0 no longer requires a PowerStarAppearObj in order to function.

## Caretaker
AnimeFunc can now be used outside of minigame Gearmos.

## LuigiTalkNpc
Now registers his message to demos. I also removed something that only triggered in hubworlds (causing a crash) but I do not actually know what it does.

## Rosetta
Now registers her message to demos.

## Kinopio
Now registers his message to demos.

## KinopioBank
Now registers his message to demos. I also removed something unused(?) about him needing a child Kinopio object? I have no idea what that was all about but he works perfectly fine without it soooo...

## Peach
Fixed a graphical issue where during Hubworld events, her parasol would be visible inside her body.

## Monte
Okay, so Piantas don't actually have any changes whatsoever. There is a glitch were they T-pose during Hubworld events. I did try to fix this but to no avail.

## PowerStarReturnDemoStarter
Now uses **Path_Arg0** and **Path_Arg1** to determine the *Camera ID* and *Camera Count* respectively. This functions similar to Launch Stars (Actually, it functions exactly like them.... lol)<br/>Also this thing was starting the hubworld music too early sooo I had to remove that feature.

## ProjMapObj (Class)
Okay this is just a modification to `MapObjActorUtil::setupInitInfoTypical((MapObjActorInitInfo *,char const *))` that lets any MapObjActor object with "Projmap" in the name use `MapObjActorInitInfo::setupProjmapMtx((bool,bool))` during it's initialization. Don't really know how to explain this one.

## SceneChangeArea
### GLE-V2
This area was given a complete overhaul in the GLE.
| Property | Name | Description |
| :---: | --- | --- |
| Obj_Arg0 | [ChangeSceneListInfo](Stages#changescenelistinfo) Index | The index into the **ZONE**'s [ChangeSceneListInfo](Stages#changescenelistinfo). If you place this in a zone, it will use the [ChangeSceneListInfo](Stages#changescenelistinfo)of that zone, not of the main galaxy. |
| Obj_Arg1 | Enable Screen Capture? | Enables/Disables the capturing of the screen. May not be available depending on the chosen wipe.<br/>**-1** = Screen Capture enabled<br/>**0** = Screen Capture disabled |
| Obj_Arg2 | Wipe Type | Wipe Type <br/>**-1** = Fade to White<br/>**0** = Fade to Black<br/>**1** = Circle<br/>**2** = Mario head<br/>**3** = Bowser (Does not support Screen Capture)<br/>**4** = Game Over (Does not support Screen Capture) |
| Obj_Arg3 | Wipe Time | The amount of time in frames that the wipe will be active for. |

For more information on setting up stage warps, see [ChangeSceneListInfo](Stages#changescenelistinfo).

#### Quirks
- The galaxy intro camera is not disabled on galaxies that have one.
- The time it takes to beat the stage is reset when changing stages
- Comet Medals, Coins and Starbits are carried over to the target stage.

### GLE-V1
This section is here for Archival purposes

**Obj_Arg0**
SceneNo: This obj arg indicates which entry in the ChangeSceneListInfo should be used. This value matches with the `SceneNo` field in the bcsv.<br/>
**Obj_Arg1**
Disable Screen Capture: if set to 1, the game will not freeze the game and do the fade, and instead continue until the fade is complete before warping the player<br/>
**Obj_Arg2**
Wipe Type: -1 = Fade to White, 0 = Fade to Black, 1 = Mario Head, 2 = Bowser Head, 3 = Circle, 4 = Game Over<br/>
**Obj_Arg3**
Wipe Time: In frames, the time that the wipe will play for. Does not affect Bowser Head, or Game Over. (This will be fixed in an update)<br/>
**Obj_Arg5** 
Game State: 0 = [InStage State](Stages), 1 = [NoStage State](Non-Stages), 2 = [Hubworld State](Hubworlds). ~~For more information on Game States, please visit the **Game State** page.~~ (Game State page no longer exists)

## SuperSpinDriver
Launch Stars now have the ability to freely be in their "Empty" state (think like the Green Launch Star from Super Mario Galaxy on the Comet Observatory).<br/>This is the main way that levels are kept in a locked state. This change requires that the file `ObjectData/SuperSpinDriverEmpty.arc` exist. The GLE provides one for you.

To use this functionality, simply activate the Launch Star's **SW_B** with some kind of switch. Turn on the switch to make the launch star be empty, turn off the switch to make the launch star activate. If a demo is active at the time **SW_B** is de-activated, the "Launch Star Appear" animation will play. Otherwise, it will just instantly be ready for use.

## TogepinScorer
Two new Obj Args were added to allow further customization of Bowling minigames.
| Property | Name | Description |
| :---: | --- | --- |
| Obj_Arg0 | Target Score | The score the player has to beat in order to complete the minigame.<br/>Default: 5000 |
| Obj_Arg7 | PowerStarID | The Power Star Id that this object belongs to. **Required**.<br/>This setting allows multiple bowling challenges in the same galaxy. |


---

# Broken Objects

## Meister
Lubba is currently not functional in the GLE. This may be fixed in a later update, but no guarantees.

## KinopioPostman
KinopioPostman is not functional in the GLE. There are no plans to restore the mail system.