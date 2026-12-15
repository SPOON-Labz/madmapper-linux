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
graphics with Mesa 26.3, kernel 7.3 with ntsync, GE-Proton11-17, MadMapper
6.2.2. The logs cover about 87 hours across 25 sessions from 10 to 15 December
2026, including sessions of about 18 and 21 hours. That is wall-clock time from
the first log line of a session to the last, so it includes time the
application stayed open.

| Feature | Result |
|---|---|
| Install of 6.2.2 and of the 6.1.3 demo | Works |
| Licence of the full version (SafeNet Sentinel HL) | Works |
| Editor, opening and saving projects, Input and Stage views, GPU materials | Works |
| Show projects with many surfaces, media, cue banks and DMX fixtures | Works |
| Art-Net output (unicast and broadcast, up to 50 fps) and node detection | Works. See Known limits: the nodes' hardware addresses, and the interface name |
| Fullscreen output on a second screen | Works |
| Movie playback | Works for one `.mp4`. Other codecs were not tried |
| Audio input (PipeWire, Pulse, Easy Effects) | Works |
| Global BPM on Manual, on audio detection, and on Ableton Link | Works |
| MIDI, including an Akai APC mini mk2 in the Control Surface module | Works when the device is plugged in before MadMapper starts |
| Developer mode, HTTP server (port 8024), OSCQuery (port 8010) | Works, including hours of use from an external controller bridge |
| NDI receive | Sources from other computers are found and loaded. The pictures were not checked |
| NDI send | MadMapper announces and publishes its own outputs. The pictures were not checked |
| Loopback and live inputs | Works |
| Touch screen | A touch no longer aborts MadMapper. Whether it acts as a click was not checked |
| Long runs, including across suspend and resume | Works. The longest sessions above stayed up overnight |

Not tested yet: USB DMX interfaces, real sACN input or output, Spout,
TouchDesigner modules, video codecs other than that one `.mp4`, NVIDIA and AMD
graphics, other distributions. Reports are welcome.

## Known limits

| Limit | What happens | What to do |
|---|---|---|
| Native Wayland | With `MADMAPPER_DISPLAY_DRIVER=wayland` the Input and Stage views blank each other. The Stage view was black in about 60% of captured frames, against 0 of 60 on `x11`. | Leave the default, `x11` (XWayland on a Wayland desktop). |
| A black "MadMapper" window on X11 | Wine keeps one of MadMapper's hidden helper windows on screen. Closing it quits MadMapper. | Install `xdotool` and `xprop`. The script then takes that window off screen a few seconds after it appears. |
| Wine DPI | MadMapper is not DPI aware. Any Wine DPI other than 96 (winecfg, `LogPixels`) stretches the window as a bitmap and the interface gets blurry. | Use `./madmapper scale`. That uses Qt's own scale factor, which stays sharp. |
| Direct3D output | That mode needs the NVIDIA DX interop extension, which Wine does not provide. The log shows MadMapper on OpenGL 4.6 (Mesa, Intel). | Use the OpenGL output. |
| Bonjour / DNS-SD | MadMapper logs that the Windows DNS-SD API is not available. | None. Service discovery stays off. NDI itself still finds sources. |
| Art-Net and hardware addresses | MadMapper finds nodes and sends them no DMX until Linux knows their hardware (MAC) addresses. `SendARP`, which MadMapper imports, is a stub in Wine 11. One ping to a node started its DMX. | `./madmapper run` sends a small datagram to every address of each connected network every 15 seconds (`MADMAPPER_NODE_SWEEP`). That filled Linux's neighbour table on one network. It has not been confirmed against a rig. Networks larger than a /22 (such as Art-Net's classic 2.0.0.0/8) are not searched: ping the nodes there. |
| Art-Net interface name | MadMapper saves the interface by name. A USB ethernet adapter is named after the port it is plugged in, so the same adapter has appeared as `eth0`, `enp0s13f0u1u4` and `enp0s20f0u1u4`. After a move MadMapper reports the interface is not available and sends nothing. | Plug the adapter back into the same port, or choose the interface again in Preferences > DMX Output. `./madmapper doctor` shows a mismatch. |
| Steam Linux Runtime updates | umu-launcher looks online for a newer runtime at every start. On a network without internet MadMapper only opened minutes later. | The script turns that check off. Update once with `UMU_RUNTIME_UPDATE=1 ./madmapper run`. A start with no internet at all has not been tried since. |
| MIDI hotplug | Wine lists MIDI devices once, at start. A controller plugged in while MadMapper was running was not listed until MadMapper was restarted (seen once). Four errors about PipeWire MIDI ports at each start can be ignored. | Plug MIDI devices in before `./madmapper run`. |
| Touch input | Qt calls `GetPointerFrameTouchInfo`, which Wine does not implement, so the first finger used to abort MadMapper (four times in one night). | `./madmapper run` writes a `qt.conf` beside `MadMapper.exe` that turns Qt's pointer messages off. No such abort has been seen since. A `qt.conf` that is already there is left alone. |
| Notch blocks | Every start logs `Notch: CodeMeter runtime not found, Notch blocks are disabled`. | Notch does not run until a CodeMeter runtime Wine can see is installed. That has not been tried. |
| USB webcams | A USB webcam was enumerated. Its media failed to load. Camera inputs saved from macOS (AVFoundation) also fail to load. | Not usable yet. |
| Crash dumps | When MadMapper aborts, its own log only says a crash was detected, and the dump it writes is empty. | The reason is in the system journal: `journalctl -b | grep 'wine:'`. |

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
