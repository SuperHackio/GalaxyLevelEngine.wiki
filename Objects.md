This page holds information on changes to existing objects, and details any new objects the Galaxy Level Engine includes.

# New Objects
This section details new objects added to the game with the Galaxy Level Engine

## ScenarioSwitch
This object is the most complex out of all the new ones.

## DemoSwitch

## MiniComet
This is purely to let users have a demo object that can be used to tell the player that comets have been unlocked.<br/>
Has no collision, no Obj Args, etc. You can likely change the model and animations that go with it yourself.

## RestartArea

## GalaxyInfoArea

---

# Modified Objects

## PowerStar, GreenStar, & GrandStar
See [Power Stars](Power-Stars).

## BenefitItemObj

## EarthenPipe

## GliBird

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
GLE-V2 added a new field to this BCSV

### RemapList.bcsv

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

## KinopioPostman (Removed)
**KinopioPostman is not functional in the GLE.** There are no plans to restore the mail system.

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

