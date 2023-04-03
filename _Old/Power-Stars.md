Power Stars in the Galaxy Level Engine have some changes made to them. Namely, how colours work.


# Power Star Colours
In order to use Power Star Colours, you'll need to add a field to your ScenarioData.bcsv file. The field's name is `PowerStarColor`, and is of type `int32`/`0x00`/`LONG`.

> *Note: The game will not crash if you do not add this field. The powerstars in the level will simply all be the default colour - Yellow*

If you have not made your scenario file yet, you can download [This File](https://github.com/SuperHackio/GalaxyLevelEngine/files/7795489/ScenarioData.zip)
 that already has the field added for you.

The value that goes into this additional field, is simply a number which indicates a frame in `PowerStarColor.btp`. In the normal SMG2, the values are:
**Power Star Colours**
- 0 = Yellow
- 1 = Bronze
- 2 = Green
- 3 = Red
- 4 = Reserved (This is used by the game to indicate an empty power star)

**Grand Star Colours**
- 0 = Yellow
- 1 = Bronze

> *Note: Grand Stars do not yet support multiple colours.*

The colours above are the colours that the GLE has built into it.

### Adding Power Star Colours
If you would like to add an additional colour, you can do that. The steps below will tell you what you need to do, however, it is up to you to figure out how to do each step. (Such as finding a tool that can do what the steps says you need to do)

1. Add the appropriate BTI files to the Power Star's BDL file (*ObjectData/PowerStar.arc*).
2. Edit the `PowerStarColor.btp` file to include the new BTI files (*ObjectData/PowerStar.arc*).
3. Edit the `PictureFont.brfnt` to include new icons for each additional star colour (and add an extra icon to take the place of star colour 4 as it will never be used). Please make sure the icons added come right after each other based on type. (PictureFont.brfnt is at *LocalizeData/\<Language>/LayoutData/Font.arc*)

Here is an example of how you need to edit the image in the font:

**Original**<br/>
![image](https://user-images.githubusercontent.com/44330283/160262398-01de5b84-b64f-4c36-92b4-14832a3f2d5d.png)
<br/>
**Correctly Modified**<br/>
![image](https://user-images.githubusercontent.com/44330283/160269326-8a01dc5f-1b0a-481e-b8f3-95eb85eb506f.png)
<br/>
***INCORRECTLY MODIFIED***<br/>
![image](https://user-images.githubusercontent.com/44330283/160262465-ee60ea24-1e70-4909-9c8e-e311fb48533a.png)

> *Note: These example images may not be correctly aligned so I recommend you make your own version if you want to use purple power stars.*

4. Edit the [GameSettings.bcsv](Game-Settings) to correct the icon indexing in the font. Set the following values
    - Set the `Param00Int` of **StarColorStart** to the value of the first character with an icon for a Power Star Colour.
    - Set the `Param00Int` of **CometColorStart** to the value of the first character with an icon for a Comet Star Colour.
    - Set the `Param00Int` of **GrandColorStart** to the value of the first character with an icon for a Grand Star Colour.

Once you've done these steps, the new power star colour should be in the game.

# Power Star Masks
Added in GLE-V2, Power Star Masks let you essentially remap a power star. Here's an example:

Let's say that you have two different levels. We'll call them "Level1" and "Level2".<br/>
Level1 has 3 stars, and Level2 has 4.<br/>
Level1 star 3 has a mask of "Level2 4"<br/>
This tells the game, that when you collect Level1 star 3, you are *actually* collecting Level2 star 4.

Pretty neat stuff here. Let me mention some use cases:
- This is **required** if you want to put a Power Star in a [Hubworld](Hubworlds) or [Non Stage](Non-Stages) stage.
- Useful if you want to use multiple map files
- Can be abused to add more than 8 stars to levels (However, these additional stars will not appear on the *Scenario Select*)

