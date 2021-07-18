## Using Color Codes

Straight out of M64MM2.

***

Saturn uses DynOS's live model loading for both character models *and* color codes. I've placed a tool in `tools/` that converts GameShark (GS) color codes to a format that Saturn can read. The tool will handle all the tricky stuff on its own, but here's the basic usage.

From Saturn's root directory:
```
python3 ./tools/dynos_cc.py <character_name>
```
Saturn will then ask you for a GS code. Simply paste a color code in and press enter.

*Note that some color codes, especially old ones, may be formatted weirdly. If you export from [M64MM](https://github.com/projectcomet64/M64MM) or [cometSpectrum](https://cmts64.xyz/), you shouldn't have any issues.*

***

### Sharing DynOS Models

When loaded, DynOS models (color codes included) cache model data and textures to `dynos/packs/<model_name>/mario_geo.bin`. Whenever the model is edited, this file must be deleted each time to reload changes.

This file, however, can be shared alone *without* requiring the `mario/` folder. This means that you can share the model while keeping important assets such as textures off-limits from editing. This isn't perfect, so you shouldn't put 100% trust into it, but it's convenient nonetheless.

***

If you'd like a sample CC to test it out with, I highly suggest taking a look at [cometSpectrum](https://cmts64.xyz/). You can find tons of color codes in there, including mine.