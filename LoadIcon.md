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