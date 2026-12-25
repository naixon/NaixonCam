<img src="docs/images/logo.png" width="96" alt="NaixonCam">

# NaixonCam

**Free CAM for 3-axis CNC machines** — from a STEP or DXF file to G-code, and on to the machine.

[Français](README.fr.md) · [Download](https://github.com/naixon/NaixonCam/releases/latest) · [Installation](docs/en/installation.md) · [User guide](docs/en/guide.md) · [Changelog](CHANGELOG.md)

![Toolpath on a STEP part](docs/en/images/toolpath.png)

## Features

- **Import** STEP parts (2.5D: plates with pockets and holes) and DXF drawings.
- **Sketch** directly on the stock: lines, polylines, rectangles, circles, arcs, splines, text, dimensions, snaps to STEP points.
- **Machining operations**: facing, 2D pocket (with islands and open sides), 2D profile (with tabs), engraving, drilling, thread milling, chamfer, corner rest machining.
- **Simulation** with estimated machining time.
- **G-code** for GRBL, LinuxCNC and Mach3, with G2/G3 arcs.
- **Machine control**: NaixonMotion board, GRBL (serial) and LinuxCNC (network), with jog, probing, overrides and a readable console log. A built-in simulator lets you try it without a machine.
- **8 languages**: English, French, German, Spanish, Portuguese, Italian, Russian, Chinese.

The program files are published in [Releases](https://github.com/naixon/NaixonCam/releases). This repository holds the documentation, not the source code.

## Quick start

1. Download the installer from the [latest release](https://github.com/naixon/NaixonCam/releases/latest) and [install it](docs/en/installation.md).
2. Import a STEP file from the **PART** tab.
3. In the **MACHINING** tab, add an operation and click the contours in the view.
4. Check the simulation, then click **Post-process** to save the G-code.

The [user guide](docs/en/guide.md) covers each step.

## Safety

A CNC machine can cause serious injury and damage. Always check the simulation and the G-code, run a first test without material, and keep the emergency stop within reach. The software's Stop button does not replace a physical emergency stop.

## Report a problem

Open an [issue](https://github.com/naixon/NaixonCam/issues) with the version number (shown at the top left of the window), what you did, and the file involved if you can share it. For a machine problem, attach the console log: **MACHINE → Console → Save**.

## License

See [LICENSE](LICENSE). Third-party components: [THIRD-PARTY-LICENSES.md](THIRD-PARTY-LICENSES.md).
