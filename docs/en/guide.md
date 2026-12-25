# User guide

[Français](../fr/guide.md) · [Back to README](../../README.md)

1. [The screen](#the-screen)
2. [Import a STEP part](#import-a-step-part)
3. [Draw a sketch](#draw-a-sketch)
4. [Set up the stock and the machine](#set-up-the-stock-and-the-machine)
5. [Create an operation](#create-an-operation)
6. [The operations](#the-operations)
7. [Simulate and export](#simulate-and-export)
8. [Control the machine](#control-the-machine)
9. [Shortcuts](#shortcuts)

Dimensions are in mm. **Z0 is the top of the stock**: depths are negative.

## The screen

Three tabs follow the order of the work:

- **PART**: import or draw.
- **MACHINING**: tools, operations, G-code.
- **MACHINE**: control the machine.

On the left, the browser lists the stock, the shapes and the operations. On the right, the settings of the selected item. At the bottom, the simulation, the G-code and the messages. Change the language at the top right.

## Import a STEP part

**PART → Import STEP.** The software is made for 2.5D parts: plates with pockets and holes.

![Imported STEP part](images/step.png)

- **Orientation:** choose which direction is the top, or click a flat face then **Selected face up**. The stock adjusts to the part.
- **Contours:** they are computed on import, each at its own Z level.
- The STEP model is not saved in the project, only its contours.

## Draw a sketch

**PART → Create a sketch.** The view moves above the stock. **Finish sketch** creates the contours to machine. To go back to it, select one of its contours then **Edit sketch**. **Import DXF (sketch)** loads a drawing that stays editable.

![Dimensioned sketch](images/sketch.png)

### Draw

- Type a value while drawing to set a length, an angle or a diameter.
- **Snaps** offer the endpoints, midpoints and centres of the sketch and of the STEP contours.
- A line that is nearly horizontal, vertical or perpendicular locks exactly, and a label shows it.
- A **dotted** line shows the alignment with the first point of the polyline. To align with another point, rest the mouse on it briefly.
- Click the first point to close the polyline: it becomes a single object.

### Dimension

**Dimension** tool (D): click two points or a side, place the dimension, type the value.

- The **first point clicked stays fixed**, the second one moves.
- Sides marked **H** or **V** stay horizontal or vertical.
- Existing dimensions keep their value.
- If a dimension conflicts with the others, the sketch is **over-constrained**. Nothing moves: the result is shown in dashes, and you choose to apply it or to keep the dimension as a reference. A reference dimension is shown in brackets; it measures without driving anything.

### Edit

The scissors menu lets you trim, join lines into one object, merge, subtract, or keep the common part of two shapes.

## Set up the stock and the machine

- **Stock:** dimensions and **work zero**. Click one of the 8 corners of the stock in the view, or choose it in the list. Default: front-left corner, top of the stock.
- **Machine:** GRBL, LinuxCNC or Mach3 format, tool changer, G2/G3 arcs, safe Z.
- **Tools:** your library of cutters, with speeds and feeds. It can be exported and imported as JSON.

Without a tool changer or a tool table, the export creates **one G-code file per tool**.

## Create an operation

Click an operation in the **MACHINING** tab, then set its tabs from left to right.

### Geometry

Click the contours in the view. The contour the click will take is shown as a thick white line.

![Contour of an open pocket](images/contour.png)

- A contour is clicked **where it is drawn**, at its own Z level, even at the bottom of a hole.
- If several contours overlap, click again to move to the next one.
- A pocket that is **open** on the edge of the part is shown by its walls only.
- In a pocket, inner shapes become islands and are not machined.

### Height

Five heights: clearance, retract, feed, top and bottom. Each one starts from a reference, with an offset. With the **Selection (face)** reference, click a face of the part: its Z is used. This is the easiest way to set the bottom of a pocket.

### Passes and entry

Depth, step-down, stepover, strategy, cutting direction, then how the tool enters the material: ramp, helix, arc or plunge, depending on the operation.

## The operations

| Operation | Use | Main settings |
|---|---|---|
| **Facing** | Flatten the top of the stock | direction, stepover |
| **2D Pocket** | Clear out a shape | strategy: concentric, back and forth or adaptive; finish allowance |
| **2D Profile** | Cut around or inside a shape | side, finishing, tabs, entry point |
| **Engraving** | Follow the line | depth |
| **Drilling** | One hole at the centre of each shape | pecking, chip breaking or single pass |
| **Thread milling** | Mill a thread | nominal diameter, pitch, internal or external, hand |
| **Chamfer** | Break an edge with a V cutter | width, clearance |
| **Corner rest machining** | Finish the corners left by a larger cutter | smaller tool, stepover |

**Open pocket:** with **Back and forth**, the tool goes slightly past the part on the open sides. With another strategy, choose the **Part outline** in **Geometry → Open sides**.

![Open pocket, back and forth](images/toolpath.png)

## Simulate and export

- **Simulate** plays the toolpath. The bottom panel gives the estimated time and the lengths.
- Read the **Messages** tab: it points out settings to check.
- **Post-process** saves the G-code.
- The **Save** icon at the top saves the project (`.json`).

## Control the machine

> Keep the emergency stop within reach. Run a first test without material.

![Machine page](images/machine.png)

**MACHINE → Configure** selects the controller. **Simulator** lets you try without a machine (NaixonMotion controller).

### NaixonMotion

Enter the IP address and port of the board, then **Connect**.

### GRBL

Choose a serial profile, then **Connect** and the USB port.

### LinuxCNC

The LinuxCNC PC must run the `linuxcncrsh` server (default port 5007):

```
linuxcncrsh -- -ini /path/machine.ini
```

The G-code is sent line by line as MDI: the machine finishes each block before the next one. Use it only on a trusted network, because this server has well-known default passwords.

### Run a program

1. **Machine home**, then bring the tool with the move buttons.
2. Set the work zero: **X0**, **Y0**, **Z0** or **Probing**.
3. **Start** runs the project G-code. **Open** loads another file.
4. **Pause** and **Stop** slow the machine down before stopping it. After a stop, **Resume at line** restarts with an automatic approach.

**Single block** waits for your go-ahead before each line.

An opened file gives way to the project G-code as soon as you change the project and return to the Machine page.

### Probing

With a plate on the stock, a setter fixed on the machine, or by touching off. With a fixed setter, Z0 is set on the table: the program must have its work zero at the **bottom** of the stock.

### Camera

A compatible industrial camera helps to place the origin on a hole, a corner or a mark: **Camera…** button. It must be calibrated first.

### Console

The console logs each command, the machine's reply and its state changes, to the millisecond. **Save** turns it into a text file to attach to a problem report.

## Shortcuts

| Key | Action |
|---|---|
| `Ctrl+Z` / `Ctrl+Y` | undo / redo |
| `F` | fit the view |
| `Del` | delete the selection |
| `Esc` | leave the current tool |

**In a sketch:**

| Key | Tool |
|---|---|
| `S` | select |
| `L` / `W` | line / polyline |
| `R` / `C` / `A` / `P` | rectangle / circle / arc / polygon |
| `D` | dimension |
| `T` | scissors |
| `X` | construction geometry |
| `Shift` | orthogonal line |
| `Ctrl+D` / `Ctrl+A` | duplicate / select all |
