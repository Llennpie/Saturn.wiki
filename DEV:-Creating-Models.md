This guide will explain the fundamentals of creating a Saturn-compatible model, as well as adding color code and/or *[CometSPARK](https://github.com/projectcomet64/SPARK)* support.
***
### Table of Contents
- *Basic Setup*
- *[Color Code Support](#adding-color-code-support)*
  - *Extra CometSPARK Lights*
  - *Default GameShark Code*
- *[Extra Eye States](#adding-extra-eye-states)*
- *[Customizable Textures](#adding-customizable-textures)*
- *[Protecting Models](#protecting-models)*
***

### Requirements
- **[Blender](https://www.blender.org/)** (2.82 or higher)
- *[Fast64](https://github.com/Fast-64/fast64)* Blender plugin

## Basic Setup

To export models for usage in Saturn, you will need to configure Fast64 to export to C. You can do so by navigating to **SM64** -> **SM64 File Settings** -> **Export type** and set to **C**.

*You do not need to specify a ROM, Decomp folder, or any other file path.*

![](https://cdn.discordapp.com/attachments/956698449871519765/956698459048644678/unknown.png)

In **SM64 Geolayout Exporter**, enable **Custom Export Path** and set the **Directory** to your model's folder (e.g. `<path_to_build_folder>/dynos/packs/CustomMario`). Set **Folder Name** to `mario` and **Geolayout Name** to `mario_geo`. 

![](https://media.discordapp.net/attachments/956698449871519765/956699344701124608/unknown.png)

Once finished, select your armature and press **Export Armature Geolayout**. Relaunch Saturn and the model should appear in the Model Packs list.

## Adding Color Code Support
Saturn models can also support color codes. Saturn identifies a color-codable part based on it's shade color value. Each part follows Mario's vanilla colors, ***except*** the gloves, which are solid green. *This was done to avoid texture lighting issues.*
```
Hat - #7F0000
Overalls - #00007F
Gloves - #007F00 (green)
Shoes - #390E07
Skin - #7F603C
Hair - #390300
```
**NOTE:** Models exported from *Fast64* sometimes have inaccurate shading colors. It is recommended to check the `model.inc.c` and verify the shading value on each Light before testing compatibility. ***MAKE SURE*** to delete `mario_geo.bin` after every model edit to reset the cached modeldata.

![](https://cdn.discordapp.com/attachments/956698449871519765/956702339329327165/unknown.png)

If done correctly, exported models should have their Lights overwritten by Saturn's CC editor. The glove color should also default back to white.

### Extra CometSPARK Lights
Saturn also has support for *[CometSPARK](https://github.com/projectcomet64/SPARK) GameShark* codes, allowing 6 more color-codable Lights to be used in a model.
```
Shirt - #7F7F00
Shoulders - #007F40
Arms - #007F40
Pelvis - #7F007F
Thigh - #7F0040
Calf - #40007F
```

CometSPARK support can be enabled in the editor under the Model Packs list.

*A model named `CmtSPARK Mario` has been shipped with Saturn as an example.*

### Adding a Default GameShark Code
You can add a default *GameShark* (.gs) code to your model, which can be enabled from within the editor. This is recommended for models that have an intended color palette (such as Luigi or Sonic).

Simply place a GS file (`.gs`) in the model folder and rename it to `default.gs`.

Once set, you can test in Saturn by right clicking your model in the model packs list and selecting **Set Model CC**.

## Adding Extra Eye States
Saturn makes use of Mario's 4 unused eye states as custom facial expressions. Model authors can specify which material/texture is swapped.

First, create a separate material for each eye expression. There are 8 max - **open (blink)**, **half (blink)**, **closed (blink)**, **left**, **right**, **up**, **down**, and **dead**.

![image](https://user-images.githubusercontent.com/44985633/160030138-ae2879e7-bfc0-4a64-8942-8a507eb6fa08.png)

Next, enter **Pose Mode** and highlight the `000-switch.001` bone (see below image).

![image](https://user-images.githubusercontent.com/44985633/160030419-9b219bf6-b484-4691-a552-a4eebee57901.png)

You can now set material overrides for each switch option (e.g. Switch Option 3 is **left**, we overwrite Mario's neutral expression with our new custom eye material we defined earlier).

![image](https://user-images.githubusercontent.com/44985633/160030562-a4743fb0-1c1b-462f-b2f6-7f113ce2ee25.png)

*See the below section for information on how to allow users to edit these defined eye textures.*

## Adding Customizable Textures
By default, textures will be embedded in the `model.inc.c` file. *Note that this does not remove or "bypass" copyright restrictions, it just reduces file sizes and makes textures harder to edit.*
However, you can also choose to export textures as easy-to-edit PNG files.

To export textures alongside a Saturn model, navigate to **Fast64** -> **F3D Global Settings** and enable **Save Textures**.

![](https://media.discordapp.net/attachments/956698449871519765/956704777692135434/unknown.png)

In each Fast3D material, make sure the **Format** is set to `RGBA 16-bit`.

![](https://media.discordapp.net/attachments/956698449871519765/956705136267390976/unknown.png)

And finally, before exporting, verify that **Save texture.inc.c separately** is disabled as it is incompatible with *DynOS*.

![](https://cdn.discordapp.com/attachments/956698449871519765/956705464261959730/unknown.png)

Exported models should now contain editable PNG textures. Note that after each model/texture edit, the `mario_geo.bin` file must be deleted (and Saturn relaunched) to reset the cached modeldata.

![](https://media.discordapp.net/attachments/956698449871519765/956705796538892288/unknown.png)

## Protecting Models
The `mario_geo.bin` file may be distributed without needing to include `mario/` folder. This file contains pre-cached model data, which restricts it from editing. In a way, this allows model authors to "protect" their models from being modified directly.

**NOTE:** If you have copyrighted/vanilla textures in your model, it ***WILL STILL BE*** included in the `mario_geo.bin` file. Be careful on distributing them publicly! (gg Nintendo)