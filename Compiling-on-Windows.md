**As of version 1.13.0 (Aug 2 2021), Saturn has been added to [sm64pcBuilder2](https://sm64pc.info/sm64pcbuilder2/)!**<br>
**This method is no longer required and should only be used if you know what you're doing. You will still need the MSYS2 terminal to [create colour codes](Using-Color-Codes).**

If you've already done all this before and want to update Saturn, see the [FAQ](FAQ).

## Set up MSYS2
Compiling on Windows requires [MSYS2](https://www.msys2.org/). Download it and launch the `MINGW64` executable (`MINGW32`/32-bit is untested).

***Do not launch standard MSYS2. Search "MINGW" in the start menu and choose 64-bit.  It has a blue icon.***

Enter `pacman -Syuu` in the prompt and hit Enter. Press `Y` when it asks if you want to update packages. This updates the packages to their latest versions.

## Dependencies

Enter this command to install necessary packages:
```
pacman -S unzip make git mingw-w64-i686-gcc mingw-w64-x86_64-gcc mingw-w64-i686-glew mingw-w64-x86_64-glew mingw-w64-i686-SDL2 mingw-w64-i686-SDL mingw-w64-x86_64-SDL2 mingw-w64-x86_64-SDL python3
```

## Building
```
git clone https://github.com/Llennpie/Saturn.git
cd Saturn
```
Copy an unmodified, vanilla ROM into the repo's directory and rename it to `baserom.us.z64`.

*Note that MSYS2's folders are different than Windows. You can run `explorer .` to open Saturn's directory on your computer.*
```
make
```
You can optionally append `-j4` where 4 is the number of cores your computer has. This may speed up the compiling process.

When finished, an executable will be created in `/build/us_pc/`.