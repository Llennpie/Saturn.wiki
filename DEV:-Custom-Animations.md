This guide will explain how to create (or replace) custom animations in Saturn.
***
### Table of Contents
- *Creating a* METAL Composer *Animation*
- *[Replacing Existing Animations with DynOS](#replacing-existing-animations-with-dynos)*
- *[Fixing the Animation for DynOS](#fixing-the-animation-for-dynos)*
- *[Completion and Final Notes](#completion-and-final-notes)*

***

### Requirements
- **[Blender](https://www.blender.org/)** (2.82 or higher)
- *[Fast64](https://github.com/Fast-64/fast64)* Blender plugin
  - Or instead, the *[MCOMP+ Fast64 fork](https://github.com/projectcomet64/cometfast64)* if creating custom animations

## Creating a *METAL Composer* Animation

Saturn supports custom animations created with the *[MCOMP+ Fast64 fork](https://github.com/projectcomet64/cometfast64)*. These files, exported as JSONs, contain both animation data and metadata (name and author).

After downloading the plugin, open the `mario.blend` and begin animating his armature in *Blender*.

Once complete, export the animation to a JSON file from the **Animation Exporter**.

![image](https://user-images.githubusercontent.com/44985633/191420719-eb57aa5b-8cd6-4702-8f07-601835206fcf.png)

Place the exported JSON file in the `dynos/anims/` folder and you're finished! Relaunch Saturn and your animation should appear under the CUSTOM... category.

![image](https://user-images.githubusercontent.com/44985633/191420917-f7ce23f3-3f7b-4725-aca7-e75c8f90d44b.png)

![image](https://user-images.githubusercontent.com/44985633/191421905-8382329d-fd83-41d7-b3d7-45ee6ec042ab.png)

## Replacing Existing Animations with DynOS

If you're instead looking to replace existing in-game animations (such as the triple jump animation) with new custom ones, you can do so with Fast64, DynOS, and a little bit of manual text editing:

### Exporting the Animation from Fast64

To export animations for usage in Saturn, you will need to configure Fast64 to export to C. You can do so by navigating to **SM64** -> **SM64 File Settings** -> **Export type** and set to **C**.

If you are using the *[MCOMP+ Fast64 fork](https://github.com/projectcomet64/cometfast64)*, navigate to **Fast64** -> **SM64 Animation Exporter** and set **Export** to **C**.

*You do not need to specify a ROM, Decomp folder, or any other file path.*

![](https://cdn.discordapp.com/attachments/956698449871519765/956698459048644678/unknown.png)

In **SM64 Animation Exporter**, enable **Custom Export Path** and set the **Directory** to a safe place on your computer. The **Name** must be set to `mario`.

![image](https://user-images.githubusercontent.com/44985633/176548596-8eb00372-e9df-4c06-a4ed-1ff5a46c4982.png)

Once finished, select your armature and press **Export Animation**.

Navigate to where the animation was saved. A folder called `mario/` should have been created where you saved the animation. Copy the `mario/` folder into your model pack's directory (the folders should align).

### Fixing the Animation for DynOS

Now that the animation is in the correct folder, we can start tweaking it to work with DynOS.

First, delete the `anim_header.h` in `mario/` as it is not required. In the `anims/` folder, delete both `data.inc.c` and `table.inc.c`. You should be left with one animation C file - `anim_<some_animation_name>.inc.c`.

You must now rename the animation file to `anim_XX.inc.c`, where `XX` is the hexadecimal code of the replaced animation. For this example, I'll be using `00`, or as it is called in-game, `MARIO_ANIM_SLOW_LEDGE_GRAB`. *You can view the list of codes associated to each animation in [mario_animation_ids.h](https://github.com/Llennpie/Saturn/blob/legacy/include/mario_animation_ids.h).*

![image](https://user-images.githubusercontent.com/44985633/176550740-e7d8eed3-3b12-4d13-893a-1d96bd0fb014.png)

Once completed, open the file in a text editor of your choice (I'll be using *Visual Studio Code*, but something like Notepad will work too).

You must now rename all instances of `mario_anim_BlahBlahBlah` to `anim_XX`. The most important part here is that **every XX in the file must be the same as the XX you chose for your filename.**

```
static const struct Animation anim_XX[] = {
    ... some numbers ...
    ANIMINDEX_NUMPARTS(anim_XX_indices),
    anim_XX_values,
    anim_XX_indices,
    0,
};

static const u16 anim_XX_indices[] = {
    ... some numbers ...
};

static const s16 anim_XX_values[] = {
    ... some numbers ...
};
```

For instance, if you wanted to replace the triple jump animation (which code is `C1`), the file must be named `anim_C1.inc.c` and must contain the structures `anim_C1`, `anim_C1_indices` and `anim_C1_values`.

### Completion and Final Notes

Once that's renamed, delete the model's `mario_geo.bin` and launch Saturn. If set up correctly, playing the animation you replaced should have the intended result. Currently, the animation mixtape is not *visually* configured to work with replaced animations, but it should still work fine.

![image](https://user-images.githubusercontent.com/44985633/176551791-07c3e50b-c0d6-4b33-a1f7-89a1b9086be3.png)
