Todo:


# Scenario.arc


## ScenarioData.bcsv
This BSCV remains mostly unchanged from vanilla SMG2. Here are a list of new features:
- The ability to add a new BCSV field called **PowerStarColor** (of type `Int32` / `0` / `LONG`) which lets you tell the game which colour a [Power Star](Power-Stars) should be. This field is optional, and if left out, all stars will use Color 0 (which is by default Yellow).
- The **PowerStarType** field no longer supports the type of "*Green*". Instead, use a type of "*Seeker*".
> *Note: You still need to use the object GreenStar in the level editor.*
- The **PowerStarType** field has a new type, "*Grand*". Use this to indicate Grand Stars.

A BCSV with this field added for you can be downloaded [here](Template-Files#ScenarioData).

## GalaxyInfo.bcsv
This BCSV has been completely re-written. Below is a table of fields and their purpose.

| Name | Data Type | Description |
| --- | :---: | --- |
| Type | STRING | Defines what type of entry this is.<br/>Valid types are: "Unlock", "TopNo", "Mode", "Mask", and "NoTicoCoin". |
| Param00Int | INT32 | If **Type** is "Unlock": The scenario this entry will unlock.<br/>If **Type** is "TopNo": The amount of stars that get put onto the top row of the Scenario Select. Max 4.<br/>If **Type** is "Mode": The Game State this galaxy uses. 0 = Stage Mode (Default), 1 = [Non-Stage Mode](Non-Stages), 2 = [Hubworld Mode](Hubworlds)<br/>If **Type** is "Mask": The Power Star ID of the star to use the [Power Star Mask](Power-Stars#Power-Star-Masks).<br/>If **Type** is "NoTicoCoin": Boolean, see [Comet Medals](Comet-Medals) for more information. Valid values are 0, and 1. |
| Param00Str | STRING | Only used if **Type** is "Mask". The galaxy and scenario to use as the [Power Star Mask](Power-Stars#Power-Star-Masks).<br/>Example: `IslandFleetGalaxy 1`. (The space is important) |

> *Note: This BCSV supports full progress checks. Read [Progress Checking](Progress-Checking) for more information on what fields can be added.*

A template BCSV can be downloaded [here](Template-Files#GalaxyInfo).


# Map.arc

## ChangeSceneListInfo

## ScenarioSettings

## StageInfo