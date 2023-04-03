New in GLE-V2, Comet Medals no longer have the following requirements:
- A stage no longer needs a Comet Medal
- The Comet Medal no longer needs to be on Scenario 1

## Disabling Comet Medals
By default, every stage will act like it has a Comet Medal. Here are steps on how to disable comet medals:

1. Edit the [GalaxyInfo.bcsv](Stages#galaxyinfobcsv) of the stage. Set the **Param00Int** of `NoTicoCoin` to `1`.
> *Note: This makes the game consider a galaxy "complete" after you get all the stars. If you do not want this behavior, skip this step, but be warned that the game can no longer say you 100%-ed the save file.*
2. Edit the [All Star List](All-Star-List) to make the [Medal Pane](All-Star-List#medalpane) of the galaxy be blank.
> *Note: This will only not show the Comet Medal icon in the [All Star List](All-Star-List) and [Galaxy Banner](GalaxyInfoArea).*
3. Delete all instances of **TicoCoin** in the stage files (using a level editor).

> *Note: The GLE will not display the Comet Medal icon on the HUD unless a Comet Medal is loaded into memory at the time.*