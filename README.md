# GlosPorts-Apps

Apps and ports for the goodluckOS handheld (GA36-MB), vibecoded with Claude and built with LÖVE 11.5. This repo collects the projects I make this way.

## Projects

| Project | What it does | Source |
|---|---|---|
| Calculator | Engineering calculator: SI suffixes (`4.7k`, `10u`), parallel resistors (`\|\|`), saved variables, circuit formulas | [`apps/calc`](apps/calc) |
| Notebook | Plain-text notes with a gamepad on-screen keyboard | [`apps/notes`](apps/notes) |
| Virtual Desktop | Windows 7-style desktop for the handheld ([details](#virtual-desktop)) | `virtual-desktop-port.zip` |

Tested on goodluckOS V0.1.0.

## How these were made

I used the [openSEEK port](https://ga36.genserek.net/ports/openseek/) as a template: I asked Claude to study how it is packaged, then build new apps in the same layout (`.puppy` entry, `run.sh`, bundled LÖVE runtime).

## Install

These steps are for Calculator and Notebook. For Virtual Desktop, see [its section](#virtual-desktop).

1. Download this repo (**Code > Download ZIP**) and unzip it on a PC.
2. Copy the `.local` and `ports` folders into `/home/player` on the device.
3. Make the files executable:
   ```sh
   cd /home/player/ports
   chmod +x calc/run.sh calc/love notes/run.sh notes/love
   ```
4. Open the app from the **Ports** category.

## Controls

| Button | Calculator | Notebook |
|---|---|---|
| D-pad | Move on keypad | Move on keyboard / pick a note |
| L / R | Switch BASIC / ENGINEERING keypad | n/a |
| A | Press key / insert formula | Press key / open note |
| B | Delete | Delete |
| X | Clear | Shift / new note |
| Y | Formula list | New line / delete note (press twice) |
| Start | Evaluate | Save and go back / quit from list |

A physical keyboard also works.

## Virtual Desktop

A Windows 7-style desktop with draggable windows, a taskbar, a Start menu and a gamepad-driven pointer. The LÖVE runtime (armhf) is bundled.

**Apps:** Image Viewer (full screen, 100% zoom), Wallpaper, Files, Settings (pointer speed, hidden files, theme, media folder) and Input Test. Images can be PNG, JPG, BMP or TGA, from `~/Pictures` by default.

### Install

```sh
unzip virtual-desktop-port.zip -d /home/player
cd /home/player/ports/virtual-desktop
chmod +x run.sh love
```

Then open **virtual-desktop** from the **Ports** category.

### Controls

| Button | Action |
|---|---|
| Left stick | Move pointer |
| A / B | Click or select / close |
| Start / Select | Start menu / show hidden files |
| D-pad | Browse the focused window, change settings |
| Y | Full-screen preview (Image Viewer) |

In full screen: **A** switches Fit/100%, **L1/R1** changes image, **Y** hides the info strip, **B** goes back. To close Input Test, hold **B** for 1.5 seconds.

### Themes

Classic Blue and Dark Slate are included. To make your own, copy a folder in `ports/virtual-desktop/themes/` and edit `theme.txt`; `themes/README.txt` lists every setting.

If something fails, check `ports/virtual-desktop/run.log`.

## Build

```sh
python3 make_icons.py   # optional: regenerate icons
python3 build.py        # writes ports/<app>/<app>.love
```

## Layout

```
apps/<app>/       source code
shared/           on-screen keyboard used by both apps
ports/<app>/      run.sh, .love file, LÖVE runtime (armhf) and libraries
.local/share/     launcher entries and icons
```

## Credits

- [openSEEK](https://github.com/rincewindcz/openseek) by [rincewindcz](https://github.com/rincewindcz) (MIT): packaging reference and source of the bundled `love` runtime and `lib/` folder.
- [LÖVE](https://love2d.org/) (zlib license).

## License

App code is MIT (see [`LICENSE`](LICENSE)). Bundled libraries keep their own licenses, listed in each `ports/<app>/lib/licenses/` (inside the zip for Virtual Desktop).
