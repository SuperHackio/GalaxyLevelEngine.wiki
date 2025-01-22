The ChangeSceneListInfo file inside the Map archive of a zone is a BCSV file that contains [Scene Change Information](Scene-Changing) that will be used for various things.

> *Note: Even though this file is on a per zone basis, certain functionalities can only access the Main Zone.<br/>(Ex: IslandFleetGalaxy, but not SorajimaBossZone)*


Below is a table containing the systems that use this file:

| Name | Access | Description |
| --- | :---: | --- |
| [SceneChangeArea](SceneChangeArea) | Per-Zone | When you enter an instance of this area, this BCSV is accessed. The actual BCSV will be located in the same zone that the area is placed in.