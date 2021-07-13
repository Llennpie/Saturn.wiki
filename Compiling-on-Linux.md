## Dependencies
This guide has been tested with 64-bit targets only. For 32-bit (untested), go [here](https://github.com/sm64pc/sm64ex/wiki/Compiling-on-Linux).

**Ubuntu**
```
sudo apt install build-essential git python3 libglew-dev libsdl2-dev
```
**Fedora**
```
sudo dnf install make gcc python3 glew-devel SDL2-devel
```
**Arch Linux**
```
sudo pacman -S base-devel python sdl2 glew
```
**Void Linux**
```
sudo xbps-install -S base-devel python3 SDL2-devel glew-devel
```

## Building
```
git clone https://github.com/Llennpie/Saturn.git
cd Saturn
```
Copy an unmodified, vanilla ROM into the repo's directory and rename it to `baserom.us.z64`. Then run:
```
make
```
You can optionally append `-j4` where 4 is the number of cores your computer has. This may speed up the compiling process.

When finished, an executable will be created in `/build/us_pc/`.