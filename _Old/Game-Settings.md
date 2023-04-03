New in GLE-V2, GameSettings.bcsv resides inside `ObjectData/SystemData.arc`, and contains global game settings. Below is a list of all settings.

| Name | Data Field | Description |
| --- | :---: | --- |
| PlayerLeft | Param00Int | Sets the amount of lives that the player starts the file with.<br/>This value is also what the game will set your live count to when you Game Over.<br/> *Note: Because I added this setting, your live count will also be saved in your save file.* |
| [LoadIcon](LoadIcon) | Data | Enables/Disables the use of the Load Icon.<br/>If LoadIcon is disabled, it will not be loaded into memory.<br/>Set **Data** to `o` for "Enable" and `x` for "Disable". (Recommended value: `o`.) |
| Player | Data | Determines which character you start save files with.<br/>Set **Data** to `Mario` to start as Mario, and `Luigi` to start as [Luigi](Using-Luigi).
| AllCompleteMessage | Data | Enables/Disables the message that gets sent to your Wii Message Board upon 100% completion of a file.<br/>Set **Data** to `o` for "Enable" and `x` for "Disable". (Recommended value: `o`.) |
| StarColorStart | Param00Int | Defines the start point for the GLE to find which character in the font is which [Power Star Colour](Power-Stars#power-star-colours).
| CometColorStart| Param00Int | Defines the start point for the GLE to find which character in the font is which [Power Star Colour](Power-Stars#power-star-colours) (for the Comet icons).
| GrandColorStart| Param00Int | Defines the start point for the GLE to find which character in the font is which [Power Star Colour](Power-Stars#power-star-colours) (for the Grand Star icons).
| MaxPages | Param00Int | The maximum amount of pages that will be used by the [All Star List](All-Star-List) |
| Message | Data & Param00Int | There may be multiple of these (at least **one is required**).<br/>These will determine which message gets displayed on your file at the File Select.<br/>**Data** is the MSBT Label to use (MSBT Labels for this function go inside `LocalizeData/<Language>/MessageData/LayoutMessage.arc/LayoutMessage/Layout_FileInfo.msbt`).<br/>**Param00Int** is how many power stars are needed to display this message.<br/>*Note: A full progress check is not available at the file select, so you can only check the number of stars on a file.*