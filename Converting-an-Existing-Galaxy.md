This page describes the process needed to convert Vanilla levels to the GLE format.

**Steps:**

1. Register the Galaxy.<br/>
To register a galaxy, simply add a new `.reg` file inside the new `ScenarioData` folder.<br/>It should simply be `<GalaxyName>.reg`.<br/>Example: `MyNewGalaxy.reg`

2. Open the galaxy's Map.arc and delete the files inside `jmp/List` (don't delete the folder itself).
3. Add into the `jmp/List` folder, a new [ChangeSceneListInfo](Stages#ChangeSceneListInfo), a new [ScenarioSettings](Stages#ScenarioSettings), and a new [StageInfo](Stages#StageInfo).
4. Save the Map.arc file
5. Open the galaxy's Scenario.arc and replace the "GalaxyInfo.bcsv" file with a new [GalaxyInfo.bcsv](Stages#GalaxyInfoBCSV) file.
6. Save the Scenario.arc file.