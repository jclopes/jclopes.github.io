---
layout: post
title:  "MiniFreak V on Linux with Bitwig"
date:   2026-12-20 15:30:00 +0100
categories: linux music
---

I wanted to use Arturia's MiniFreak V in Bitwig on Linux. After a couple of web searches I managed to launch and play sounds with MiniFreak V on wine but there was some UI breaking bugs.
The problem was the popup menus. They showed up in the middle of the screen and closed right away. I fixed that with two small patches to Wine.

My setup: Arch Linux, sway, Wine 11.23, Bitwig 6.1 and MiniFreak V 5.1.2.
I only tested it in demo mode, both bitwig and MiniFreak V, I haven't tried to activate them yet.

## Disclaimer

This post and the patches were made with the help of AI (Claude). It traced the problem in Wine's code, wrote the fix and helped me write this post. I tested all the steps on my computer.
The patches are not official, and Wine doesn't accept AI written code, so I'm just sharing them here in case they help someone. Use them at your own risk.

## What we'll do

1. Install MiniFreak V in its own Wine prefix.
2. Patch Wine's X11 driver to fix the menus, and build only that file.
3. Make a copy of Wine with the patched driver, so the system Wine stays untouched.
4. Load the MiniFreak V VST3 in Bitwig with yabridge, using the patched Wine copy.
5. Make music!

## What you need

- Wine (I used 11.23).
- Bitwig Studio.
- yabridge, the latest from the [master branch](https://github.com/robbert-vdh/yabridge). At the time of writing this post, the 5.1.1 release, and the distro packages built from it like the one in Arch, don't work well with Wine 9.22 and newer.
- The tools to compile one file of Wine. On Arch: `sudo pacman -S --needed wine base-devel`

## Install MiniFreak V

Download the Windows installer from the [MiniFreak V download page](https://www.arturia.com/support/downloads-manuals/product/minifreak-v) and install it in its own Wine prefix:

```
export WINEPREFIX=$HOME/.wine-minifreak
wine ~/Downloads/MiniFreak_V__5_1_2_6282.exe /VERYSILENT /SUPPRESSMSGBOXES /NORESTART /SP-
```

If Wine asks to install Gecko you can cancel it.
The installer also fails to unpack WebView2. That is only used for the Arturia login window, and since I haven't tried to activate yet I don't know if it matters.

## Fix the menus

MiniFreak V is made with the JUCE framework. Wine treats its popup menus as normal windows, so the desktop puts them in the center of the screen and gives them focus. JUCE then thinks the menu lost focus and closes it. I saw this on sway and on GNOME.
On sway there was also a black and white frame around the menus. That's the menu shadow being drawn wrong.

The patches:

- [wine-juce-popups-unmanaged.patch]({{ site.url }}/files/minifreak-v-linux/wine-juce-popups-unmanaged.patch) fixes the menu position and the closing.
- [wine-layered-alpha-without-shape.patch]({{ site.url }}/files/minifreak-v-linux/wine-layered-alpha-without-shape.patch) fixes the frame around the menus.

Both only change Wine's X11 driver, so there is no need to build all of Wine.
Get the source of the same version you have installed (check with `wine --version`), apply the patches and build only that one file.
I made the patches for 11.23, so with other versions they might need small changes.

```
mkdir -p ~/src
cd ~/src
curl -LO https://dl.winehq.org/wine/source/11.x/wine-11.23.tar.xz
tar xf wine-11.23.tar.xz
cd wine-11.23
patch -p1 < ~/Downloads/wine-juce-popups-unmanaged.patch
patch -p1 < ~/Downloads/wine-layered-alpha-without-shape.patch
./configure --enable-win64 --without-mingw
make -j8 dlls/winex11.drv/winex11.so
```

I didn't want to touch the system Wine, so I made a copy just for this and replaced the driver there.
These are the Arch paths, other distros might have Wine in a different place:

```
mkdir -p ~/.local/share/wine-popupfix/bin ~/.local/share/wine-popupfix/lib ~/.local/share/wine-popupfix/share
cp /usr/bin/wine /usr/bin/wineserver ~/.local/share/wine-popupfix/bin/
cp -a /usr/lib/wine ~/.local/share/wine-popupfix/lib/
cp -a /usr/share/wine ~/.local/share/wine-popupfix/share/
cp dlls/winex11.drv/winex11.so ~/.local/share/wine-popupfix/lib/wine/x86_64-unix/
~/.local/share/wine-popupfix/bin/wine --version
```

Now you can try the standalone version:

```
WINEPREFIX=$HOME/.wine-minifreak ~/.local/share/wine-popupfix/bin/wine "$HOME/.wine-minifreak/drive_c/Program Files/Arturia/MiniFreak V/MiniFreak V.exe"
```

## Bitwig

With yabridge installed, add the folder with the VST3 plugin and sync:

```
yabridgectl add "$HOME/.wine-minifreak/drive_c/Program Files/Common Files/VST3"
yabridgectl sync
```

yabridge uses the `wine` in your PATH, so Bitwig needs to be started with `WINELOADER` pointing to the patched copy:

```
WINELOADER=$HOME/.local/share/wine-popupfix/bin/wine bitwig-studio
```

I start Bitwig from wofi, so I made a copy of its desktop file with the variable in it:

```
mkdir -p ~/.local/share/applications
sed "s|^Exec=bitwig-studio|Exec=env WINELOADER=$HOME/.local/share/wine-popupfix/bin/wine bitwig-studio|" /usr/share/applications/com.bitwig.BitwigStudio.desktop > ~/.local/share/applications/com.bitwig.BitwigStudio.desktop
```

Bitwig finds the plugin in `~/.vst3`. Add MiniFreak V to an instrument track and that's it, menus included.

## Notes

- If you have the MiniFreak hardware, syncing it with the plugin over USB doesn't work in Wine. There is an experimental [artwine-bridge](https://github.com/arti5an/artwine-bridge) project for that, I haven't tried it.
- The patched copy stays on the Wine version you built it from. It keeps working when the system Wine updates, but to move to the new version you need to redo the patch step.
