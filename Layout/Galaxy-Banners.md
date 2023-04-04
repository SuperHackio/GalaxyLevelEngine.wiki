Galaxy banners are stored inside `/ObjectData/GalaxyInfoTexture.arc`, and they are stored in the [BTI](https://luma.aurumsmods.com/wiki/BTI) file format.<br/>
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

As of GLE-V2, you may also create a special banner for a locked galaxy for use in tandem with a [GalaxyInfoArea](Objects#GalaxyInfoArea).<br/>The format for these special banners is `UnknownGalaxy_<GalaxyName>`, where you replace `<GalaxyName>` with the internal name of the galaxy.<br/>Example: `UnknownGalaxy_IslandFleetGalaxy`.

> *Note: There can only be 1 special banner per galaxy.*