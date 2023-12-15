The GLE has a special feature for when you get every single registered star - A Message will be sent to the Wii Message Board.<br/>
Normally, this is just the picture with all the stars in SMG2, but you can customize this to send a custom letter and a custom image.<br/>
Currently, the GLE only supports the use of `AllCompleteImage.bin`.

> *Note: You can disable the use of this feature by going into [GameSettings.bcsv](Game-Settings) and setting `Data` for **AllCompleteMessage** to "x". (Without quotes).<br/>**Turning this feature off is not available in GLE-V2**.*

The text is inside *LocalizeData/\<Language>/MessageData/SystemMessage.arc*, in `WiiMessage.msbt`.

Below is a list of information on what is and is not supported by the System:
- The image *must* be `512`x`424` pixels in size
- The image must not contain an embed color profile (image program dependent)
- You can strip metadata off of the file to reduce it's size
- The image must be in JPEG format
- The JPEG must be encoded with Huffman coding
- The image program should use Baseline DCT encoding (Progressive and Optimized DCT weren't tested yet)
- YCbCr 4:4:4 and everything below seem to work
- Keep the resulting file (with or without metadata) below 150 kb

Once you have a JPEG image, rename it to `AllCompleteImage.bin` and replace the file inside `ObjectData/WiiMessageImage.arc`

> *Note: The programs on this page have been tested already. Other programs may work, but are untested.*


## Adobe Photoshop CS4
Here are the settings to use when saving the image in **JPEG** format.

![Adobe Photoshop](https://user-images.githubusercontent.com/44330283/147809623-bd64ef26-d633-4995-bb57-92d63c076f40.png)

## Paint.net
Here are the settings to use when saving the image in **JPEG** format.

![Paint dot net](https://user-images.githubusercontent.com/44330283/147810310-bc171174-2ba6-4203-bfb8-6c19cc703cdb.png)
