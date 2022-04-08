## Welcome!<br/>
Thanks for choosing to use the **Galaxy Level Engine** (GLE) for your SMG2 mod!<br/>
These guides will help you get setup and ready to use the GLE for your mod.

Pick the guide that best suits what you're looking for.
- [Start a New GLE Project](#Starting-a-New-Project)
- [Convert an Existing Project to GLE](#Converting-an-Existing-Project)
- [Update a Project's GLE Version](#Updating-a-Project)

> *Note: In order to use the GLE, you will need (at minimum) intermediate SMG hacking knowledge, such as:*
>
> *- How to setup a editable game dump.*<br/>
> *- How to use a SMG level editor.*<br/>
> *- How to use a "Binary Comma Separated Values" (BCSV) editor.*<br/>
> *- How to release SMG mods for Riivolution.*
>
> *Once you are comfortable with navigating SMG's filesystem and external SMG modding tools, you are ready to make your own GLE powered Super Mario Galaxy mod!*

---

# Starting a New Project
So you want to start a new project eh?

The first thing that you need to do to start a new GLE project, is to setup your game files. You should already know how to do this.<br/>
Once your fresh game files are ready, we need to initialize the Galaxy Level Engine:


# Converting an Existing Project
So you want to convert an existing project eh?

The first thing you want to do, is download the current GLE version's base files. You can find them on the [Releases page](../releases).



### Converting a Galaxy from vanilla SMG2 to GLE-V2

1. [Register the galaxy to ScenarioData](#How-to-Register-a-Galaxy)
2. Open the galaxy's Map.arc and delete the files inside `jmp/List` (don't delete the folder itself).
3. Add into the `jmp/List` folder, a new [ChangeSceneListInfo](Stages#ChangeSceneListInfo), a new [ScenarioSettings](Stages#ScenarioSettings), and a new [StageInfo](Stages#StageInfo).
4. Save the Map.arc file
5. Open the galaxy's Scenario.arc and replace the "GalaxyInfo.bcsv" file with a new [GalaxyInfo.bcsv](Stages#GalaxyInfoBCSV) file.
6. Save the Scenario.arc file.


# Updating a Project
So you want to update the GLE version of your project, eh?

Please select which GLE version you currently have:

- [GLE-V1](#Updating-to-GLE-V2)

## Updating to GLE-V2
Todo...




---

# Individual Tutorials
This section covers common setup tasks that are shared between all the above tutorials.

### How to Initialize the Galaxy Level Engine
What does it mean to Initialize the GLE?<br/>The GLE is in an initialized state when you are able to boot the game, and reach the File Select.

Follow these steps to Initialize the GLE:

1. If you haven't already, download the GLE files from the [Releases page](../releases).<br/>
Make sure that you download the GLE version that corresponds to your game's region:
    - If you live in North America, 
    - If you live in South America, Europe, or Australia, 
    - If you live in Japan, 

> *Note: Make sure you don't accidentally download the template hack!*
2. Inside the downloaded .zip file,
3. t

### How to Register a Galaxy
To register a galaxy, simply add a new `.reg` file inside the new `ScenarioData` folder.<br/>It should simply be `<GalaxyName>.reg`.<br/>Example: `IslandFleetGalaxy.reg`

### How to finish a guide




this guide sucks