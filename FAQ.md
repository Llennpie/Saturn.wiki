## FAQ

The most common questions answered.

***

### How do I update Saturn?

From Saturn's directory, you can pull the latest changes using:
```
git pull
make
```
If you didn't delete the `build/` folder or repository, updating should only take about 10-15 seconds.

### Where are Saturn's files on Windows?

If you followed the [Windows guide](https://github.com/Llennpie/Saturn/wiki/Compiling-on-Windows), Saturn's repository will be located in your home folder.

If you need help finding where this is located, type `pwd -W` in MSYS2.

### Can I move Saturn's exe somewhere else?

Yes, you can! You'll need these files too:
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
I suggest copying instead of moving, so you can still update/recompile from MSYS2 without waiting.<br>
Also note that sharing the exe is still considered piracy, just like sharing a ROM file.

### Why are my color code textures not changing?

When a color code is loaded, DynOS caches it to make the game load faster the next time. If you want to reload your color code, simple delete `mario_geo.bin` under `build/us_pc/dynos/packs/<color_code>/mario_geo.bin` and relaunch the game.

### Will you ever add ___________ ?

Maybe...

### My question isn't listed. Where can I ask for help?

I have a Discord server [here](https://discord.gg/rGqREG2kYv). You can ask for help in the `#saturn` channel, and I'll try to reply ASAP. I also post Saturn updates, news, previews and more there.