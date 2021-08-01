## FAQ

The most common questions answered.

***

- **What are the default controls?**

  - By default, the control scheme is:
    
    ```
    (A) = X
    (B) = C
    (Z) = Z
    START = Enter
    [R] = E
    [L] = Q

    Analog Stick = Arrow Keys
    C-Stick = WASD

    Fullscreen = Left Alt + Enter
    ```

    This can be reversed back to sm64ex's control scheme using the build flag `PJ64_CONTROLS` (`make PJ64_CONTROLS=0`). You may have to delete your build folder and `sm64config.txt` in your [config filepath](https://github.com/Llennpie/Saturn/wiki/File-Guide).

- **How do I update Saturn?**

  - From Saturn's directory, you can pull the latest changes using:

    ```
    git pull
    git reset --hard origin/machinima
    git pull
    make
    ```
    If you didn't delete the `build/` folder or repository, updating should only take about 10-15 seconds.

- **Where are Saturn's files?**

  - See the [File Guide](https://github.com/Llennpie/Saturn/wiki/File-Guide).

- **Can I move Saturn's exe somewhere else?**

  - Yes, you can! You'll need these files too:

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
    *Also note that sharing the exe is still considered piracy, just like sharing a ROM file.*

- **Why are my color code textures not changing?**

  - When a color code is loaded, DynOS caches it to make the game load faster the next time. If you want to reload your color code, simply delete `mario_geo.bin` under `build/us_pc/dynos/packs/<color_code>/mario_geo.bin` and relaunch the game.

- **Will you ever add ___________ ?**

  - Maybe...

- **My question isn't listed. Where can I ask for help?**

  - I have a Discord server [here](https://discord.gg/rGqREG2kYv). You can ask for help in the `#saturn` channel, and I'll try to reply ASAP. I also post Saturn updates, news, previews and more.