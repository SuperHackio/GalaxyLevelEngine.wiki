> *Note: This only applies to GLE-V3 and up*

This object lets you activate the Credits layout from the original game.<br/>Generally you'll use this in a level dedicated to being a credits level.

| Field | Type | Status | Description |
| :---: | :---: | :---: | ----- |
| SW_APPEAR | Switch<br/>***[REQUIRED]*** | NEW | When activated, the credits will start playing on top of the active gameplay. |
| SW_DEAD | Switch | NEW | Gets activated when the credits have finished |
| SW_B | Switch | NEW | Activate this switch to have the credits pause when the next "page turn" would occur.<br/>Deactivate this switch to resume the credits. |

When the credits are finished, SW_DEAD is activated (if setup, that is), however, the layout will remain on screen until the next scene change.<br/>It is recommended that once the credits are complete, you warp the player elsewhere to get rid of the layout.<br/>Alternatively, edit the layout's animations to make it end while being invisible.