# MMDVM_HS for Pi-Star

[![Firmware build](https://github.com/MW0MWZ/MMDVM_HS/actions/workflows/firmware.yml/badge.svg?branch=master)](https://github.com/MW0MWZ/MMDVM_HS/actions/workflows/firmware.yml)
[![Latest release](https://img.shields.io/github/v/release/MW0MWZ/MMDVM_HS?label=release&sort=semver)](https://github.com/MW0MWZ/MMDVM_HS/releases/latest)
[![Latest pre-release](https://img.shields.io/github/v/release/MW0MWZ/MMDVM_HS?include_prereleases&label=pre-release&sort=semver)](https://github.com/MW0MWZ/MMDVM_HS/releases)
[![Release date](https://img.shields.io/github/release-date-pre/MW0MWZ/MMDVM_HS?label=released)](https://github.com/MW0MWZ/MMDVM_HS/releases)

This is Pi-Star's fork of [G4KLX's MMDVM_HS](https://github.com/g4klx/MMDVM_HS). Its `master` is upstream's `master` with one commit on top: the files below, which build the firmware for every supported hotspot board on every push and publish each release with a manifest and checksums for Pi-Star to upgrade a hotspot's modem from. The firmware itself is upstream's, unchanged; fixes and features go to upstream as pull requests. [`README.md`](README.md) is upstream's.

## What this fork adds

| Path | What it is |
|---|---|
| [`boards.json`](boards.json) | The board map: each hotspot board by the name Pi-Star knows it by (the ids from Pi-Star 4's `pistar-modemupgrade`, plus aliases), the config in [`configs/`](configs) it is built from, and for boards on the Pi's serial port the GPIO lines on the STM32's BOOT0 and RESET pins (and the serial port, where it is not the modem's usual one). |
| [`scripts/release_build.sh`](scripts/release_build.sh) | Builds every config in `boards.json` from the committed tree, then writes `<id>.bin` per board, `firmware.json` and `SHA256SUMS`. |
| [`.github/workflows/firmware.yml`](.github/workflows/firmware.yml) | Runs the build on every push and pull request, and publishes a release when a version is tagged. |
| `FORK.md` | This file. |

The build fails when a config in `configs/` is not used by any board in `boards.json`, so a board added upstream is never silently left out. It also fails when two boards would report the same board name, TCXO, duplex and host link but take different images, because a running board could not then be matched to its image.

## Releases

Each [release](https://github.com/MW0MWZ/MMDVM_HS/releases) carries:

- `<id>.bin` for every board in `boards.json` (for example `hs_hat.bin`, `zum_rpi.bin`, `hs_hat_nano_hotspot.bin`).
- `firmware.json`, the manifest (`"format": 1`). For every board it lists the id, name and aliases, the config, the image file, size and SHA-256, and the exact version string the image reports to MMDVM-Host (which ends `GitID #<commit>`). It also gives the board name, TCXO, duplex, host link (`serial` or `usb`) and how to flash the image:
  - serial boards: `stm32flash` from `0x08000000`, entering the bootloader through the board's BOOT0 and RESET GPIO lines;
  - USB boards: `dfu-util` to the USB bootloader at `0x08002000` (device `1eaf:0003`, alt 2).
- `SHA256SUMS`, covering the images and the manifest.

To check a release by hand: `sha256sum -c SHA256SUMS`.

Releases are tagged with the firmware's version from [`version.h`](version.h):

- `vX.Y.Z` is a release, and becomes the latest release.
- `vX.Y.Z-<suffix>` is a pre-release: `-test` while a change is being tried, `-beta` once it works.

A tag that does not match `version.h` fails the build. Builds that are not tagged are named `vX.Y.Z-g<commit>`.

## Following upstream

When upstream's `master` moves on, this fork's commit is rebased onto it and `master` is force-pushed. Branch `pre-release` keeps the fork's earlier firmware line (CA6JAU's later commits, receiver tuning, v1.6.3).

## Building

The build needs the ARM GCC toolchain, `make`, `git`, `jq` and the [STM32F10X_Lib](https://github.com/juribeparada/STM32F10X_Lib) submodule. To build every board as CI does, in Docker:

    git clone --recurse-submodules https://github.com/MW0MWZ/MMDVM_HS
    cd MMDVM_HS
    docker run --rm -v "$PWD":/src -w /src debian:bookworm-slim bash -c '
      apt-get update && apt-get install -y --no-install-recommends gcc-arm-none-eabi \
        libnewlib-arm-none-eabi libstdc++-arm-none-eabi-newlib make git jq binutils bsdextrautils
      git config --global --add safe.directory /src
      scripts/release_build.sh dist'

The images, `firmware.json` and `SHA256SUMS` are written to `dist/`. Only committed changes are built. To build one board by hand, see [README.md](README.md).
