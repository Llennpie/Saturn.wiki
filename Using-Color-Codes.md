## Using Color Codes

Straight out of M64MM2.

***

Saturn uses DynOS's live model loading for both character models *and* color codes. I've placed a tool in `tools/` that converts GameShark (GS) color codes to a format that Saturn can read. The tool will handle all the tricky stuff on its own, but here's the basic usage.

Go to Saturn's root directory:
```
cd C:/your/pc/path/to/Saturn
```
Use the script (replace `<character_name>` with your CC's name):
```
python3 ./tools/dynos_cc.py <character_name>
```
Saturn will then ask you for a GS code. Simply paste a color code in and press enter.

*Note that some color codes, especially old ones, may be formatted weirdly. If you export from [M64MM](https://github.com/projectcomet64/M64MM) or [cometSpectrum](https://cmts64.xyz/), you shouldn't have any issues.*

***

### Editing Textures

Yup, that's right! Just like other models, the textures of your color codes can be edited too. This is specific to each color code, so you can have different textures for different characters (for example, one character has evil red eyes instead).

Your color codes are stored at `dynos/packs/<character_name>/`. Inside the model folder, you should see a file named `mario_geo.bin` and a folder named `mario/`. You can edit any of the textures inside `mario/` *but keep the filenames the same*.

When finished, make sure you delete `mario_geo.bin`. This is a cached file and must be deleted in order to reload textures. It's recreated whenever the game launches, so you'll have to do it each time. See below for what this file is used for.

***

### Sharing DynOS Models

When loaded, DynOS models (color codes included) cache model data and textures to `dynos/packs/<model_name>/mario_geo.bin`. Whenever the model is edited, this file must be deleted each time to reload changes.

This file, however, can be shared alone *without* requiring the `mario/` folder. This means that you can share the model while keeping important assets such as textures off-limits from editing. This isn't perfect, so you shouldn't put 100% trust into it, but it's convenient nonetheless.

***

If you'd like a sample CC to test it out with, I highly suggest taking a look at [cometSpectrum](https://cmts64.xyz/). You can find tons of color codes in there, including mine.