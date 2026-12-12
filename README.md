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
| `./madmapper doctor` | Checks the installation, free disk space, the networks and the devices that answer on them, the Art-Net interface MadMapper sends on, and MIDI devices. Exits with 1 when something needs attention. |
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
| `MADMAPPER_NODE_SWEEP` | `15` | Seconds between two searches for Art-Net nodes while MadMapper runs; `0` turns them off (see Known limits) |
| `UMU_RUNTIME_UPDATE` | `0` | `1` lets umu-launcher update the Steam Linux Runtime at this start (see Known limits) |

Your Linux files are on drive `Z:` inside MadMapper.

## What works

Tested on one machine: CachyOS (Arch), niri (Wayland), Intel Meteor Lake
graphics with Mesa 26.3, kernel 7.3 with ntsync, GE-Proton11-17.

- Installing MadMapper 6.2.2 and MadMapperDemo 6.1.3 from scratch
- Licence authorisation of the full version
- The editor, opening projects, the Input and Stage views, GPU materials
- 6 launches out of 6 without a crash on the `x11` driver
- Developer mode, the HTTP server (port 8024) and OSCQuery (port 8010), driven
  for hours by an external controller bridge
- Show projects with 35 surfaces, 128 media and DMX fixtures
- Art-Net output to a rig over ethernet (unicast, 50 fps) and Art-Net node
  detection
- A fullscreen output on a second screen
- Movie playback
- Audio input and BPM detection
- A MIDI controller (Akai APC mini mk2) through the Control Surface module
- NDI: sources from other computers are found and loaded, and MadMapper's own
  NDI outputs are announced (the pictures were not checked)
- A ten-hour run, across a suspend and resume of the computer

Not tested yet: USB DMX interfaces, sACN, Spout, Notch blocks, TouchDesigner
modules, which video codecs play, NVIDIA and AMD graphics, other
distributions. Reports are welcome.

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
- **Art-Net needs the nodes' hardware addresses.** MadMapper found the nodes
  but sent them no DMX until Linux knew their hardware (MAC) addresses, and
  under Wine nothing asks for them: `SendARP`, which MadMapper imports, is not
  implemented in Wine 11. One ping to a node started its DMX. `./madmapper run`
  therefore sends a small datagram to every address of each connected network
  every 15 seconds, which makes Linux ask. It was measured to fill Linux's
  table, but has not run against a rig yet. Networks larger than a /22 (such
  as Art-Net's classic 2.0.0.0/8) are not searched: ping the nodes there.
- **The Art-Net interface is saved by name.** A USB ethernet adapter is named
  after the port it is plugged in, so after moving it MadMapper reports that
  the interface is not available and sends nothing until it is chosen again in
  Preferences > DMX Output. `./madmapper doctor` shows this.
- **The Steam Linux Runtime is not updated.** umu-launcher looks online for a
  newer one at every start, and on a network without internet MadMapper only
  opened minutes later. The script turns that check off. To update the runtime,
  start once with `UMU_RUNTIME_UPDATE=1 ./madmapper run`.
- **Plug MIDI devices in before starting MadMapper.** A controller plugged in
  while MadMapper runs was not listed until MadMapper was restarted (seen
  once). The log also shows four errors about PipeWire MIDI ports at each
  start; they can be ignored.
- **Touch screens.** A touch on MadMapper's window used to abort it: its Qt
  calls `GetPointerFrameTouchInfo`, which Wine does not implement. `./madmapper
  run` now writes a `qt.conf` beside `MadMapper.exe` that turns Qt's pointer
  messages off, and touches no longer crash it. Whether a touch acts as a
  click was not checked. A `qt.conf` that is already there is left alone.
- **Crash dumps are empty.** When MadMapper aborts, its own log only says a
  crash was detected. The reason is in the system journal:
  `journalctl -b | grep 'wine:'`.

## How it works

`./madmapper install` puts everything under `MADMAPPER_HOME`:

- `umu-<version>/`: umu-launcher, which runs Proton inside the Steam Linux
  Runtime container without Steam
- `GE-Proton<version>/`: the Wine build
- `prefix/`: the Wine prefix with MadMapper, its settings and its licence

Both downloads are pinned to a version and verified against a checksum, so a
show machine never changes runtime by itself. To move to a newer GE-Proton,
change the version and checksum at the top of the script.

umu-launcher keeps the Steam Linux Runtime in `~/.local/share/umu`. It is
downloaded at the first install and left as it is afterwards. It would
look online for a newer one at every start, which held a start up for five
minutes on a network without internet, so the script turns that check off
(`UMU_RUNTIME_UPDATE=0`). A start with no internet at all has not been tried
since. Set `UMU_RUNTIME_UPDATE=1` to let it update.

## Uninstall

```bash
./madmapper stop
rm -rf ~/.local/share/madmapper-linux ~/.local/share/applications/madmapper-linux.desktop
```

Remove `~/.local/share/umu` too if nothing else uses umu-launcher.

## License

MIT, see [LICENSE](LICENSE). MadMapper is a trademark of garageCube.
