This page describes the process needed to convert Vanilla levels to the GLE format.

**Steps:**

1. Register the Galaxy.<br/>
To register a galaxy, simply add a new `.reg` file inside the new `ScenarioData` folder.<br/>It should simply be `<GalaxyName>.reg`.<br/>Example: `MyNewGalaxy.reg`

2. Open the galaxy's Map.arc and delete the files inside `jmp/List` (don't delete the folder itself).
3. Add into the `jmp/List` folder, a new [ChangeSceneListInfo](ChangeSceneListInfo), a new [ScenarioSettings](ScenarioSettings), and a new [StageInfo](StageInfo).
4. Save the Map.arc file
5. Open the galaxy's Scenario.arc
6. Replace the "GalaxyInfo.bcsv" file with a new [GalaxyInfo.bcsv](GalaxyInfo) file.<br/>Optionally replace the "ScenarioData.bcsv" file with a new [ScenarioData](ScenarioData) file that supports Power Star Colors. (you will have to remake your scenario data.)
6. Save the Scenario.arc file.