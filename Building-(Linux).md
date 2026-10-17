This guide will teach you how to build and run Team Comtress 2 locally!

## Requirements notes

You will need a recent version of Podman. Team Comtress 2 has been tested on Podman 5.6. You can install Podman through [Homebrew](https://brew.sh/) if your distro only supplies an older version.

## Building

```bash
cd src
./buildallprojects
./game_clean/dlpak.sh
```

## Debugging

Use your preferred debugger on the `tc2_linux` binary.
