# Installation

[Français](../fr/installation.md) · [Back to README](../../README.md)

## Windows (64-bit)

Two files are offered in the [latest release](https://github.com/naixon/NaixonCam/releases/latest):

| File | Use |
|---|---|
| **NaixonCam-Setup-x.y.z.exe** | Installer. You choose the folder; no administrator rights needed for a per-user install. |
| **NaixonCam-x.y.z-portable.exe** | Portable version: runs without installation, for example from a USB stick. |

### Windows shows a warning

The program is not digitally signed yet, so Windows SmartScreen may show "Windows protected your PC". Check that you downloaded the file from this repository, then click **More info → Run anyway**.

## Open files

The installer associates `.step`, `.stp`, `.dxf` and `.svg` files with the program: use **Open with** in the file explorer.

## Update

NaixonCam tells you when a new version is available. It asks GitHub once a day at most; you can turn it off in **Parameters → Updates**. Nothing installs by itself.

Download the new installer and run it over the old version. Before an update, save your projects (**Save** icon, `.json` file).

## Connect a machine

- **NaixonMotion**: network cable; default port 4002.
- **GRBL**: USB; install the driver of the USB-serial chip of your board if Windows does not find it.
