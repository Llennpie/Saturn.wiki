## Editing Textures

This is for editing game textures or loading texture packs.<br>
For editing textures on color codes or models, see the guide [here](Using-Color-Codes).

***

In the build folder, there should be a folder called `res/`. Inside of here is `base.zip`, a ZIP file containing all of the game's textures. Don't modify anything in this file directly.

Inside `base.zip`, copy the `gfx/` folder back out into `res/`. You can then modify any textures in this copied folder, and they will be loaded when you start Saturn. For instance, Mario's textures can be found at `gfx/actors/mario/` (does not include color codes).

If you'd like to save this as a texture pack, simply put your edited `gfx/` folder into a zip file and call it anything. It can be loaded alongside `base.zip`. Make sure you don't share any unedited textures in these folders (you should only keep the ones you edited), as Nintendo's assets are still copyrighted.

***

### Loading Texture Packs

As mentioned above, texture packs can be loaded from `res/`. Place the ZIP file in `res/`, but don't delete or edit `base.zip`. You can now launch Saturn. You may have a black screen for a few seconds, this is normal especially when loading high quality textures.

You can load any texture packs for the PC port using this method. There are some really good ones you can find on the [sm64pc forum](https://sm64pc.info/forum/).