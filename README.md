# ArchLegion

[![CI](https://github.com/autcir/archlegion/actions/workflows/ci.yml/badge.svg)](https://github.com/autcir/archlegion/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-yellow.svg)](LICENSE)

Turns a fresh Arch Linux into a development workstation, one phase at a time. Written for a Lenovo Legion Y520 and tested on that laptop.

**Read the scripts before you run them.** They install packages, change system settings and use `sudo`. On another computer, look at `config/pacuser.conf` first: the CPU undervolt is on by default.

## Start

On an Arch Linux already installed, with a user that can use `sudo`:

```bash
git clone https://github.com/autcir/archlegion.git
cd archlegion
nano config/pacuser.conf   # your name, time zone, GPU, what to install
./pacmaster.sh --test      # changes nothing: checks that every phase is there
./pacmaster.sh             # the menu
```

The menu runs one phase, or all of them in order. Its messages are in Italian.

| Phase | What it does |
| --- | --- |
| 1 | KDE Plasma, PipeWire audio and the graphics driver for the GPU it finds |
| 2 | `yay` and, if you turn it on, Optimus Manager to switch between Intel and NVIDIA |
| 3 | Power, memory and network settings, UFW firewall, Fail2Ban |
| 4 | Docker with NVIDIA support, Kubernetes tools, Node.js, Python, editors, cloud command lines |
| 5 | Shell, aliases, icons and periodic maintenance |
| 99 | A check before you restart |

Arch not installed yet? [archinstall/](archinstall/README.md) has a configuration to start from, and [docs/](docs/README.md) the installation by hand.

## Guides

- [Desktop and graphics](docs/01-desktop.md)
- [System utilities](docs/02-utils.md)
- [Software](docs/03-software.md), with pages for [PostgreSQL](docs/software/postgress.md), [GNOME Keyring](docs/software/gnome_keyring.md), [DroidCam](docs/software/droid_cam.md) and [Rclone](docs/software/rclone.md)

## Contributing

A report from another Legion model helps a lot: [open an issue](https://github.com/autcir/archlegion/issues/new/choose) with the model, the GPU and the phase. To change the code, read [CONTRIBUTING.md](CONTRIBUTING.md).

Released under the [MIT licence](LICENSE).
