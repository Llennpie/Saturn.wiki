## File Guide

So, where is everything, anyway?

***

**Config/save files path**
```
[WINDOWS]  %APPDATA%/Roaming/v64saturn/
[LINUX]    ~/.local/share/v64saturn/
```
*You can get a 100% save file [here](https://cdn.discordapp.com/attachments/864636093651484672/864997798829883412/sm64_save_file.bin).*

**Build folder paths**
```
Custom Textures:    build/us_pc/res
Custom Models:      build/us_pc/dynos/packs
Color Codes:        build/us_pc/dynos/colorcodes

------

You can download PC port texture packs online, or copy gfx from the base.zip back out into res and customize them yourself.

Color codes have separate individual textures in their file paths.
After editing textures or model data, you will have to delete mario_geo.bin to reload the model when Saturn starts.
```
**MSYS2 path**

In case you lost where your Saturn repo is on Windows, type `pwd -W` in MSYS2 to find it. It's typically located in:
```
C:/msys2/home/<username>/
```
You can also type `explorer .` to open a file explorer window in the current directory.

***

In case you want to separate Saturn binaries from MSYS2 and only use the exe, you can copy it out of the build folder.<br>
You must, however, include these files together:
```
[WINDOWS]

saturn.us.f3dex2e.exe
libdiscord-rpc.dll
res/
dynos/

[LINUX]

saturn.us.f3dex2e
libdiscord-rpc.so
res/
dynos/
```
Note that sharing the exe is still considered piracy, just like sharing a ROM file.