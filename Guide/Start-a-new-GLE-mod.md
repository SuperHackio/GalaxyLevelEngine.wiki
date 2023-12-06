> *Note: This page is under construction*

## Introduction

Welcome to the Galaxy Level Engine Setup Guide!

This guide assumes that you are starting a brand new project that will use GLE.<br/>**If this is not the case**, and you intend on converting a Vanilla mod to a GLE mod, please visit the [Convert an existing mod to GLE](Convert-an-existing-mod-to-GLE) guide instead.

> *Note: This guide will only ever show the setup for the latest version of Galaxy Level Engine. If you want to use an older version for whatever reason, you will need to figure out any differences from this guide on your own.<br/><br/>This version of the guide is for GLE-V3.*

## Before you begin
If this is your first time using Galaxy Level Engine, please be sure to **[read the Home page first](https://github.com/SuperHackio/GalaxyLevelEngine/wiki)**, as it lists knowledge prerequisites that you will need to have in order to understand GLE.

If you intend on using 3rd party extensions in addition to GLE, please ensure the extension has support for GLE (or at the very least, that GLE doesn't break it, or it break GLE). A list of 3rd party extensions that have been tested can be found at the [Compatibility](Compatibility) page.

> *Note: This guide will be demonstrated using the NTSC-U version of SMG2, however the process is identical for all regions of the game.*

> *Note: You should setup GLE before any 3rd party extensions so that you can ensure you setup GLE itself correctly.*

# Chapter 1: Filesystem Setup

Congratulations! If you made it this far with your confidence intact, that means you're (probably) ready to start the setup process.

By the end of this chapter, you will be able to do the following:
- Boot the game
- See the title screen
- Selecting a file will restart the File Select scene

## Step 1: Download GLE
First thing's first, we'll need to download Galaxy Level Engine!
1. Visit the Galaxy Level Engine [Releases](https://github.com/SuperHackio/GalaxyLevelEngine/releases) page, and find the latest version.
2. Click the title of the release to go to that version's release page.
3. Scroll down to the "Assets" section
4. Download Galaxy Level Engine.<br/>**Do not download the template hack or Source Code by mistake!**

> *Note: Inside the download is a folder for Dolphin. This guide will only use the contents of the Riivolution folder.*

## Step 2: Preparing your Workspace
With GLE in hand, it's time to prepare the workspace for your project.
1. Create a new folder. Preferably in a place where you will be able to find it easily in the future.<br/>**This folder will be referred to as your "Workspace Folder" in the future.**
2. Rename your Workspace Folder to be one of the following formats: (For this example, the mod is named "SMG2: My Epic Adventure")
    - Shorthand (SMG2MEA)
    - Expanded (SuperMarioGalaxy2MyEpicAdventure)
    - Condensed (SMG2_MyEpicAdventure)
3. Inside your Workspace Folder, create a new folder called `riivolution` (all lowercase)

## Step 3: Making a Riivolution XML
With your Workspace Folder at the ready, it's time to make the Riivolution XML. This is what players will use to play your mod, and what you'll be using to launch the mod for testing.

### Where you live matters
Super Mario Galaxy 2 is a game that was localized to 5 unique regions. When you are developing your mod, you will only need to account for the region that your main Wii is using. Each region has a unique letter associated with it:
- NTSC-U = E
- PAL = P
- NTSC-J = J
- NTSC-K = K
- NTSC-W = W

In this guide, replace X with the letter of your region, and replace \<Y\> with the long form (the text on the left of the Equals sign in the list above)

1. Create a new text file
2. Rename the text file to be one of the following formats: (For this example, the mod is named "SMG2: My Epic Adventure")
    - Shorthand (SMG2MEA-\<Y\>)
    - Expanded (SuperMarioGalaxy2MyEpicAdventure-\<Y\>, Not recommended)
    - Condensed (SMG2_MyEpicAdventure-\<Y\>)
    - Regionalized Shorthand (SMG2MEA-SB4X01)
    - Regionalized Expanded (SuperMarioGalaxy2MyEpicAdventure-SB4X01, Not recommended)
    - Regionalized Condensed (SMG2_MyEpicAdventure-SB4X01)
3. Change the file extension to `.xml`
4. Open the XML file in a text editor