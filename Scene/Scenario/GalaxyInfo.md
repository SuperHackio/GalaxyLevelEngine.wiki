The `GalaxyInfo.bcsv` file inside the Scenario Archive now holds a lot more data in it.

Below is a table of the new fields and their purpose.

| Name | Data Type | Description |
| --- | :---: | --- |
| Type | STRING | Defines what type of entry this is.<br/>Valid types are: "Unlock", "TopNo", "Mode", "Mask", and "NoTicoCoin". |
| Param00Int | INT32 | If **Type** is "Unlock": The scenario this entry will unlock.<br/>If **Type** is "TopNo": The amount of stars that get put onto the top row of the Scenario Select. Max 4.<br/>If **Type** is "Mode": The Game State this galaxy uses. 0 = [Stage Mode](Normal-Stage) (Default), 1 = [Non-Stage Mode](Non-Stage), 2 = [Hubworld Mode](Hubworld-Stage)<br/>*(GLE-V2+)* If **Type** is "Mask": The Power Star ID of the star to use the [Power Star Mask](#Power-Star-Masks).<br/>*(GLE-V2+)* If **Type** is "NoTicoCoin": Boolean, see [TicoCoin](TicoCoin) for more information. Valid values are 0, and 1.<br/>*(GLE-V3+)* If **Type** is "PageNumber": The default [AllStarList](AllStarList#setting-default-pages) to use. |
| Param00Str | STRING | Only used if **Type** is "Mask". The galaxy and scenario to use as the [Power Star Mask](#Power-Star-Masks).<br/>Example: `IslandFleetGalaxy 1`. (The space is important) |

> *Note: This BCSV supports full progress checks. Read [Progress Checking](Progress-Checking) for more information on what fields can be added.*









## Power Star Masks
Added in GLE-V2, Power Star Masks let you essentially remap a power star. Here's an example:

Let's say that you have two different levels. We'll call them "Level1" and "Level2".<br/>
Level1 has 3 stars, and Level2 has 4.<br/>
Level1 star 3 has a mask of "Level2 4"<br/>
This tells the game, that when you collect Level1 star 3, you are *actually* collecting Level2 star 4.

Pretty neat stuff here. Let me mention some use cases:
- This is **required** if you want to put a Power Star in a [Hubworld](Hubworlds) or [Non Stage](Non-Stages) stage.
- Useful if you want to use multiple map files
- Can be abused to add more than 8 stars to levels (However, these additional stars will not appear on the *Scenario Select*)