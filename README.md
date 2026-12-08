# madmapper-linux

Run [MadMapper](https://madmapper.com) on Linux. One script downloads a pinned
[GE-Proton](https://github.com/GloriousEggroll/proton-ge-custom) and
[umu-launcher](https://github.com/Open-Wine-Components/umu-launcher), installs
the Windows build of MadMapper into its own Wine prefix and starts it.

This is an unofficial community project, not affiliated with or supported by
garageCube. MadMapper itself is not included: you need your own installer and,
for the full version, your own licence.

## Quick start

Download the Windows installer from your
[MadMapper account](https://madmapper.com/myaccount/downloads) (or the demo
from the website), then:

```bash
git clone https://github.com/SPOON-Labz/madmapper-linux.git
cd madmapper-linux
./madmapper install ~/Downloads/MadMapperSetup_6.2.2.exe
./madmapper run
```

The first install downloads about 800 MB (GE-Proton and the Steam Linux
Runtime) and takes a few minutes. It also adds a MadMapper entry to your
application menu.

The full version shows its Authorisation Manager on first start; log in there
as you would on Windows.

## Requirements

- An x86_64 Linux with a working OpenGL 4 driver (Mesa or NVIDIA)
- `bash`, `curl`, `tar`, `python3` and coreutils
- X11, or Wayland with XWayland
- About 4 GB of free disk space
- Optional: `xdotool` and `xprop`, used to hide a stray black window (see
  Known limits)

No Wine, Steam or distribution package is needed.

## Commands

| Command | What it does |
|---|---|
| `./madmapper install <MadMapperSetup.exe>` | Downloads the runtime and installs MadMapper. Run it again with a newer installer to update. |
| `./madmapper run [project]` | Starts the newest installed MadMapper. `project` is a Linux path to a `.madproject` folder or a `.mad` file. |
| `./madmapper stop` | Stops MadMapper and its Wine processes. |
| `./madmapper scale <factor>` | Sets the UI scale: 1 is 100%, 1.25 is 125%, 2 is 200%. Applies at the next start. |
| `./madmapper enable <feature>` | Turns a MadMapper feature on. Quit MadMapper first. |
| `./madmapper disable <feature>` | Turns it off again. |
| `./madmapper path` | Prints where everything is stored. |

Features for `enable` and `disable`:

| Feature | What it switches |
|---|---|
| `developer-mode` | MadMapper's developer tools |
| `http-server` | MadMapper's internal HTTP control server on port 8024 |

The HTTP server is an undocumented MadMapper interface. It listens on every
network interface without authentication, so only enable it on a network you
trust. Check it with:

```bash
curl 'http://127.0.0.1:8024/get?url=/mm/application/project_folder'
```

Environment variables:

| Variable | Default | Meaning |
|---|---|---|
| `MADMAPPER_HOME` | `~/.local/share/madmapper-linux` | Where the runtime and the Wine prefix live |
| `MADMAPPER_DISPLAY_DRIVER` | `x11` | `x11` or `wayland` (see below) |

Your Linux files are on drive `Z:` inside MadMapper.

## What works

Tested on one machine: CachyOS (Arch), niri (Wayland), Intel Meteor Lake
graphics with Mesa 26.3, kernel 7.3 with ntsync, GE-Proton11-17.

- Installing MadMapper 6.2.2 and MadMapperDemo 6.1.3 from scratch
- Licence authorisation of the full version
- The editor, opening projects, the Input and Stage views, GPU materials
- 6 launches out of 6 without a crash on the `x11` driver
- Developer mode, the HTTP server (port 8024) and OSCQuery (port 8010)

Not tested yet: fullscreen outputs on a second screen, MIDI controllers, USB
DMX interfaces, NDI, Spout, Notch blocks, TouchDesigner modules, video codecs,
NVIDIA and AMD graphics, other distributions. Reports are welcome.

## Known limits

- **Native Wayland flickers.** With `MADMAPPER_DISPLAY_DRIVER=wayland` the
  Input and Stage views blank each other: the Stage view was black in about
  60% of captured frames, against 0 of 60 on `x11`. That is why `x11` (through
  XWayland on Wayland desktops) is the default.
- **A black "MadMapper" window on X11.** Wine keeps one of MadMapper's hidden
  helper windows on screen. With `xdotool` and `xprop` installed the script
  takes it off screen a few seconds after it appears; without them it stays.
  Do not close it yourself: that quits MadMapper.
- **Do not change the Wine DPI.** MadMapper is not DPI aware, so with any Wine
  DPI other than 96 (winecfg, `LogPixels`) Wine stretches the window as a bitmap
  and the interface gets blurry. `./madmapper scale` uses Qt's own scale factor
  instead, which stays sharp.
- **OpenGL only.** MadMapper's Direct3D output mode needs the NVIDIA DX interop
  extension, which Wine does not provide, so MadMapper falls back to OpenGL.
- **Service discovery is off.** MadMapper logs that the Windows DNS-SD API is
  not available, so Bonjour discovery does not work.

## How it works

`./madmapper install` puts everything under `MADMAPPER_HOME`:

- `umu-<version>/`: umu-launcher, which runs Proton inside the Steam Linux
  Runtime container without Steam
- `GE-Proton<version>/`: the Wine build
- `prefix/`: the Wine prefix with MadMapper, its settings and its licence

Both downloads are pinned to a version and verified against a checksum, so a
show machine never changes runtime by itself. To move to a newer GE-Proton,
change the version and checksum at the top of the script.

umu-launcher keeps the Steam Linux Runtime in `~/.local/share/umu`.

## Uninstall

```bash
./madmapper stop
rm -rf ~/.local/share/madmapper-linux ~/.local/share/applications/madmapper-linux.desktop
```

Remove `~/.local/share/umu` too if nothing else uses umu-launcher.

## License

MIT, see [LICENSE](LICENSE). MadMapper is a trademark of garageCube.
