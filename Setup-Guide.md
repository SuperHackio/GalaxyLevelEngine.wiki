## Welcome!<br/>
Thanks for choosing to use the **Galaxy Level Engine** (GLE) for your SMG2 mod!<br/>
These guides will help you get setup and ready to use the GLE for your mod.

> *Note: In order to use the GLE, you will need (at minimum) intermediate SMG hacking knowledge, such as:*
>
> *- How to setup a editable game dump.*<br/>
> *- How to use a SMG level editor.*<br/>
> *- How to use a "Binary Comma Separated Values" (BCSV) editor.*<br/>
> *- How to release SMG mods for Riivolution.*
>
> *Once you are comfortable with navigating SMG's filesystem and external SMG modding tools, you are ready to make your own GLE powered Super Mario Galaxy mod!*
>
> *This guide assumes you will know how to work with SMG/2 already.*

---

# Initilizing the GLE
What does it mean to Initialize the GLE?<br/>The GLE is in an initialized state when you are able to boot the game, and reach the File Select.

Follow these steps to Initialize the GLE:

1. Download the Galaxy Level Engine from the releases page. (Don't download the template hack by mistake!)
2. Extract the archive and follow the steps inside the readme to know where to put everything. (Replace files if asked)

If everything was placed correctly, you should be able to run the game and get to the File Select!

Right now, if you were to create a new file, it would be sparkly as if it were 100% completed... because it technically is.<br/>
Next comes the process of Creating a New Galaxy, which you can read about [here](Creating-a-New-Galaxy).

And that's pretty much it! You're all setup. You can take a look at the topics on the right for information on how to use other aspects of the GLE.<br/>
It is recommended that you first setup the [SavePointList](SavePointList) to start with.

# Making a Riivolution XML
Below is a GLE Ready XML for you to use. The code is not included so I don't have to update this constantly.

Replace `[Your Hack Name]` with the name of your hack, properly englished.<br/>
Replace `[yourhackname]` with the name of your hack, but all lower case and with no spaces<br/>
Replace `[YourHackName]` with the name of your hack's root folder on the SD card. Usually this is just the name if you hack, properly capitalized, but with no spaces.
```xml
<wiidisc version="1">
  <id game="SB4">
    <region type="E"/>
    <region type="P"/>
    <region type="J"/>
  </id>
  <options>
    <section name="[Your Hack Name]">
      <option name="Enabled">
        <choice name="Enabled">
          <patch id="[yourhackname]" />
        </choice>
      </option>
    </section>
  </options>
  <patch id="[yourhackname]" root="/[YourHackName]">
    <folder external="AudioRes" disc="/AudioRes" create="true"/>
    <folder external="LayoutData" disc="/LayoutData" create="true"/>
    <folder external="LocalizeData" disc="/LocalizeData" create="true"/>
    <folder external="ObjectData" disc="/ObjectData" create="true"/>
    <folder external="ParticleData" disc="/ParticleData" create="true"/>
    <folder external="ScenarioData" disc="/ScenarioData" create="true"/>
    <folder external="StageData" disc="/StageData" create="true"/>
    <folder external="SystemData" disc="/SystemData" create="true"/>
    <!-- Paste the GLE code in the space below this comment -->

  </patch>
</wiidisc>
```