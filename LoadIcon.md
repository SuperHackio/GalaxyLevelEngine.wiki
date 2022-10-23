LoadIcon is a new layout that was added to the GLE in GLE-V2, intended to be used for a simple animation to play when a stage is loading.

The GLE comes with a `LoadIcon.arc` that you can use in your own projects.

## Custom Loading icons
The Load Icon is very simple. If you make your own, please ensure the following:
- There needs to be a Null Pane that is a child of the root Null Pane named "LoadIcon"
- The following animations are required:
  - Appear
  - Wait
  - Disappear

Aside from those requirements, you can do whatever you want with this layout.<br/>You could make it take up the whole screen, or keep it to a corner (like the provided layout does).

### Misc. Information
The loading layout is triggered when the following conditions are met:
- There is a stage being loaded
- A System Wipe is active and filling the screen
- The player hasn't died. (If you die in a stage, the loading icon won't appear when reloading the stage)
- The stage being loaded takes a while (meaning stages that load really quickly won't display the layout at all, or if timed correctly, the Disappear animation only will play).

The loading icon can be disabled completely via [GameSettings.bcsv](Game-Settings)

The Wait animation will continue playing even if the Disappear animation was triggered (if the Disappear animation is setup correctly).

# Pre-made Layouts
Here are some additional layouts that you can download and use in your own project. [Download them here](https://github.com/SuperHackio/GalaxyLevelEngine/files/9845858/GLE-Load-Icons.zip), previews below: (click play on the gif)

### (Default) Launch Star
The default LoadIcon that you get when you install the Galaxy Level Engine.<br/>
![LaunchStar](https://user-images.githubusercontent.com/44330283/197377522-4478c998-90b1-4eab-b1b8-e4f3bc93ec9f.gif)


### 8-Bit Mario Walking
An animation of Mario walking from Super Mario Bros. on the NES.<br/>
![8BitMario](https://user-images.githubusercontent.com/44330283/197377528-15e22fe7-40cb-4204-b7a8-8680d456c219.gif)

### SMG Save Icon (Big)
The icon used when saving the game in Super Mario Galaxy (scaled up).<br/>
![SMGSaveBig](https://user-images.githubusercontent.com/44330283/197377564-f6c4bf98-df42-4c1e-99d3-97c4aeb458ce.gif)


### SMG Save Icon (Small)
The icon used when saving the game in Super Mario Galaxy. This one is at the same size as it is in that game.<br/>
![SMGSaveSmall](https://user-images.githubusercontent.com/44330283/197377566-5b7a980b-25d6-46af-9265-b21348f61eb3.gif)


### Spinning Power Star (30fps)
A spinning Power Star. Spins slowly.<br/>
![PowerStar30](https://user-images.githubusercontent.com/44330283/197377568-e4fd9b2e-4f73-4718-af2e-f28520d04cd5.gif)


### Spinning Power Star (60fps)
A spinning Power Star. Spins quickly.<br/>
![PowerStar60](https://user-images.githubusercontent.com/44330283/197377569-52c681a1-c5f4-49be-91f6-1a94589222ee.gif)
