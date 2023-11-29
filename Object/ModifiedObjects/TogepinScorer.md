Two new Obj Args were added to allow further customization of Bowling minigames.

| Field | Type | Status | Description |
| :---: | :---: | :---: | ----- |
| ObjArg0 | INT32 | Same as<br/>GLE-V2 | The score the player has to beat in order to complete the minigame.<br/>Default: 5000 |
| ObjArg7 | INT32 | Same as<br/>GLE-V2<br/>***[REQUIRED]*** | The Power Star Id that this object belongs to.<br/>This setting allows multiple bowling challenges in the same galaxy. |
| SW_A | Switch | | Gets activated when the mini-game starts and deactivated again when it ends. |
| SW_B | Switch | | Gets activated when the player is inside a TogepinAttackFoulArea |
| LinkNamePos | GeneralPos | ***[REQUIRED]*** | `マリオ位置`: Player's position after the mini-game |