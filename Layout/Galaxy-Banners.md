Galaxy banners are stored inside `/ObjectData/GalaxyInfoTexture.arc`, and they are stored in the [BTI](https://lumasworkshop.com/404) file format.<br/>
The image must have the following settings:
- Width: 256
- Height: 72
- Format: You choose, but `CMPR` is recommended. Palette formats don't show up properly.
- Mag Filter: Linear recommended.
- Min Filter: Linear recommended.
- Horizontal Wrapping: Clamp
- Vertical Wrapping: Clamp

The name of the bti file should match the galaxy it belongs to. (*Example: DigMineGalaxy.bti*)<br/>
The GLE also comes with 2 special filenames: `1UnknownGalaxy.bti` and `UnknownGalaxy.bti`.
- 1UnknownGalaxy.bti: This is used when the galaxy is locked behind 1 star.
- UnknownGalaxy.bti: This is used when the galaxy is locked behind any other star amount.

As of GLE-V2, you may also create a special banner for a locked galaxy for use in tandem with a [GalaxyInfoArea](Objects#GalaxyInfoArea).<br/>The format for these special banners is `UnknownGalaxy_<GalaxyName>`, where you replace `<GalaxyName>` with the internal name of the galaxy.<br/>Example: `UnknownGalaxy_IslandFleetGalaxy`.<br/>A galaxy must have a matching MSBT label inside `/LocalizeData/<language>/MessageData/SystemMessage.arc/SystemMessage.msbt`. (`GalaxyName_UnknownGalaxy_IslandFleetGalaxy`, for example)

> *Note: There can only be 1 special banner per galaxy.*

# Important Notes
## File Order
Inside the archive, the special UnknownGalaxy banners **must** be located after the normal galaxy banners. For Example:

**This is WRONG**
- UnknownGalaxy_UnderGroundDangeonGalaxy.bti
- UnderGroundDangeonGalaxy.bti

**This is CORRECT**
- UnderGroundDangeonGalaxy.bti
- UnknownGalaxy_UnderGroundDangeonGalaxy.bti

You can use [WiiExplorer](https://github.com/SuperHackio/WiiExplorer) to rearrange the files to be correct.<br/>
If the files are not in the correct order, the special UnknownGalaxy banner will ALWAYS be used, even if the normal one would be used otherwise.

## Special Banner Text
In order for the special banners to work (`UnknownGalaxy_IslandFleetGalaxy`) there **MUST** be a corresponding MSBT Label (`GalaxyName_UnknownGalaxy_IslandFleetGalaxy`) inside `/LocalizeData/<language>/MessageData/SystemMessage.arc/SystemMessage.msbt`.<br/>If the text is not present, the special banner will not be triggered.<br/>If the text exists and the banner does not, the game will fail to change the texture on the layout so it will use whatever was last used (white if nothing).