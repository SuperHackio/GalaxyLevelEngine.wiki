The GLE emptied out SMG2's vanilla StationedFileInfo table, so there is more RAM available for stages!

In the vanilla game, you only have about 15MB of RAM. With the GLE, you now have a total of 21MB.<br/>(There's actually 23MB, but 2MB are reserved for GLE things like [TrackControl.bcsv](Custom-Music) and whatever else may come in the future. This reserved amount is subject to change.)

If your stage needs more memory, please edit the [HeapSizeExcept.bcsv](https://luma.aurumsmods.com/wiki/HeapSizeExcept) file inside `/ObjectData/SystemDataTable.arc`.




---

Fun fact, the [HeapSizeExcept.bcsv](https://luma.aurumsmods.com/wiki/HeapSizeExcept) is the only BCSV inside `SystemDataTable.arc` to be unchanged from vanilla SMG2 in the GLE.