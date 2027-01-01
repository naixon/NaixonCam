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
- **Orientation locked:** as soon as the project contains an operation, the part no longer rotates. To turn it over, delete the operations first.
- The model is saved in the project with its contours.

### Check the tool access

**PART → Draft** colours the part as seen from the spindle, along Z:

- **green**: the tool reaches the face from above;
- **orange**: side, a vertical wall cut with the flank of the tool;
- **red**: unreachable face, pointing down or hidden. The part must be turned over. The underside is always red.

![Draft analysis](images/draft.png)

Change the orientation to compare: the colours follow. **Minimum draft** sets the angle under which a sloping wall counts as a side. The analysis does not take the tool diameter or length into account.

### Measure

**Measure** button (or the **I** key). On hover, the item lights up and its size is shown; the blue points (ends, middle, centre) can be clicked too.

- **One click**: position of a point, length of an edge, diameter of a circle, diameter and depth of a hole, Z level and area of a face.
- **Two clicks**: distance, ΔX, ΔY, ΔZ and angle. Between two circles or holes: **Centre**, **Min** or **Max**.
- Click a value to copy it. Click an empty area or press Esc to clear.

A value preceded by “≈” comes from a free-form surface or curve: it is approximate (about 0.02 mm on a distance).

## Draw a sketch

**PART → Create a sketch.** The view moves above the stock. **Finish sketch** creates the contours to machine. The cross next to it, **Cancel sketch**, drops what was done since the sketch was opened; **Ctrl+Z** brings it back. To go back to a sketch, select one of its contours then **Edit sketch**. **Import DXF (sketch)** loads a drawing that stays editable.

![Dimensioned sketch](images/sketch.png)

### Draw

The arrow next to the tool opens all the drawing tools:

- **Line**, **polyline**, **rectangle**, **circle**.
- **Arc** by 3 points, or by its centre, start and end. The arc follows the direction in which you turn around the centre.
- **Ellipse**: the centre, the end of the first axis, then the other axis. Typed values are the full lengths of the axes.
- **Inscribed polygon**: the diameter is measured across corners. **Circumscribed**: it is measured across flats (a 13 mm wrench, for example). **From one side**: both ends of a side, then the side where the shape should be. The number of sides is set at the bottom of the view. A side that is almost horizontal or vertical snaps exactly; with **Shift**, it always snaps.
- **Construction line** (X): dashed, never machined. The button applies to the selection; with nothing selected, it applies to what you draw next until you turn it off.

- Type a value while drawing to set a length, an angle or a diameter.
- **Snaps** offer the endpoints, midpoints and centres of the sketch and of the STEP contours.
- A line that is nearly horizontal, vertical or perpendicular locks exactly, and a label shows it.
- A **dotted** line shows the alignment with the first point of the polyline. To align with another point, rest the mouse on it briefly.
- Click the first point to close the polyline: it becomes a single object.

### Dimension

**Dimension** tool (D): click a side, a circle or two points, type the value, then Enter. The dimension places itself.

- To choose its place, click beside the shape before validating, or drag its text afterwards with the Select tool.
- After a first side, a **second side** gives the distance if they are parallel, otherwise the angle.
- **Double-click** a dimension (Select tool) to change its value.
- Values accept calculations: `50/2`, `12.5+3`, `2*(10-1.5)`.
- A value typed while drawing becomes a dimension. The angle of a line does not.
- **Polygon**: a side gives its length, a second click on the opposite side gives the size across flats, two opposite corners give the Ø across corners. Only one of these sets the size; the next ones are reference dimensions.
- **Ellipse**: a click near the end of an axis gives the length of that axis.
- **Arc**: a click gives the radius. Click both ends for the distance, then **Tab** for the angle.
- The **first element clicked stays fixed**, the second one moves, unless another dimension holds it: then the first one moves. To place a hole in a part, click the side of the part, then the centre of the hole.
- Sides marked **H** or **V** stay horizontal or vertical. To tilt a polygon, use its rotation handle or its Rotation field.
- Existing dimensions keep their value.
- If a dimension conflicts with the others, the sketch is **over-constrained**. Nothing moves: the result is shown in dashes, and you choose to apply it or to keep the dimension as a reference. A reference dimension is shown in brackets; it measures without driving anything.

**Dragging a shape with the mouse**: its dimensions hold.

- Only what is not dimensioned changes. A fully dimensioned shape moves as a block.
- **H** and **V** sides, right angles and joined lines are kept too.
- Another shape linked by a dimension follows without changing shape. A dimension taken from the origin holds the shape in place.
- A reference dimension holds nothing.
- To resize several dimensioned shapes together, use the **Scale** field: the dimensions take their new values.

### Edit

The **scissors** button starts the last tool used. Its arrow opens the **Modify** menu:

- **Trim** (T): cuts off what sticks out.
- **Offset** (O): copies a shape at a given distance. Put the mouse on the side you want, the result is shown dashed, then click. Joined lines and arcs are offset together.
- **Fillet** (G) and **Chamfer**: click a corner of a rectangle, polygon or polyline, or the meeting point of two lines. **Shift**: all corners of the shape. The value 0 makes the corner sharp. For two lines that do not touch, click one, then the other. The chamfer distance is measured along each side.
- **Join**, **merge**, **subtract** and **common part**.

A rounded or chamfered corner keeps its dimensions: they are taken from the sharp corner. The same value for all corners can also be set in the fields of the shape. Between two separate lines, the fillet shortens the lines, so their length dimensions change.

### Finding your way while drawing

- **Right-click** (without dragging): the first one finishes the current shape, the next one leaves the tool. Dragging with the right button moves the view.
- **Alignment**: pass the mouse over one or two points, then move away. A dashed line appears when you are horizontal or vertical to these points, and the point snaps to where they cross. For a midpoint, pause on it for a moment.
- **Marks**: a small square next to each horizontal side (lying line) or vertical side (standing line).
- **Snapping while moving**: when a corner, midpoint or centre of the shape comes close to a point of another shape, it lands exactly on it. Both shapes stay free afterwards.
- **Colours**: lines, selection, snapping, marks and dimensions are set in **Parameters › Colors › Sketch**.

### Text

In the list of drawing tools, choose **Text**, then click where the writing starts. Type your text in the panel on the right; **Enter** starts a new line.

- **Font** and **style**: every font installed on the computer. **Font file…** opens a `.ttf` or `.otf` file.
- **Letter height**: the height of the capitals, in millimetres.
- **Letter spacing**: a negative value brings the letters closer. **Alignment**: for a text on several lines.
- The text is moved, turned, dimensioned and anchored by its frame, like a rectangle.

To machine it, a single click takes the whole text:

- **Engrave**: the cutter follows the edge of the letters.
- **2D pocket** on the text: the letters are hollowed out.
- **2D pocket** on a shape around the text: the letters stand out.

The cutter must fit inside the strokes: if it is too large, parts of the letters are not hollowed out.

If you change the text later, the operations follow. A project also opens on a computer that does not have the font: the text keeps its shape, but it cannot be changed.

### Origin and anchor

The origin (X0 Y0) is the small orange circle where the X and Y axes cross. You can dimension from it with the **Dimension** tool: it never moves.

- Drag a shape towards the origin: a corner, an end or a centre snaps to it as soon as it is close. When you release, it is **anchored**: a small anchor appears and that point no longer moves.
- A point drawn directly on the origin is anchored too.
- An anchored shape can still change size and turn around its anchor.
- To release it, click the anchor, then **Release** (or **Delete**), or select the shape and click **Release** in its fields.
- If you turn off snapping to points, nothing snaps to the origin.

### Linked points

- Drop a corner, an end or a centre of a shape on that of another one: the two points are **linked**, and a small chain link appears. A shape drawn from or to a point of another shape is linked there too.
- Both shapes then move together. If one changes size, the other shifts to stay on the common point.
- A midpoint snaps, but does not link.
- To separate them, click the chain link then **Release** (or **Delete**), or select one of the shapes and click **Release** in its fields.
- To snap without linking, clear **Link snapped points** in the **Display** menu.

### Degrees of freedom

At the bottom left, the sketch shows how many **degrees of freedom** are left: the values that can still change. A free rectangle has 4 (X and Y position, width, height). Each dimension, anchor or link removes some.

A shape that has none left turns **green**: it is fully fixed. You do not need to fix everything to machine it. The colour is set in **Parameters › Colors › Sketch**.

### Display

The eye button shows or hides the **marks and links**, the **dimensions** and the **points**. It also holds the **snap grid** and its step. Hidden dimensions still hold the shapes; they come back with the **Dimension** tool. The boxes, except the grid, are remembered.

### Repeat

Select the shapes first, then open the **Repeat** menu with the arrow of the next button:

- **Mirror**: click the line or side used as the axis, construction lines included, or two points.
- **Circular pattern**: click the centre, set the count and the angle, then **Enter**. At 360°, the instances are spread over the full turn.
- **Rectangular pattern**: count and step in X and Y, then **Enter**. The step goes from one instance to the next; a negative step copies to the left or downwards.
- **Duplicate** (Ctrl+D).

The count includes the original. The copies are independent: changing the original does not change them, and they have no dimensions.

## Set up the stock and the machine

- **Stock:** dimensions and **work zero**. Click one of the 8 corners of the stock in the view, or choose it in the list. Default: front-left corner, top of the stock.
- **Position of the part in the stock:** tick **Part centred**, or give a margin on each side. The part and its toolpaths do not move: the stock changes.
- **Machine:** NaixonMotion, GRBL, ISO format or [your own post-processor](post-processors.md), tool changer, G2/G3 arcs, safe Z.
- **Tools:** your library of cutters, with speeds and feeds. It can be exported and imported as JSON.

Without a tool changer or a tool table, the export creates **one G-code file per tool**.

### A tool that is not at size

In **Tools**, the **Ø correction** plays the part of the "wear" value of a CNC control.

1. Machine a small pocket with its finishing, for example 30 × 30.
2. Measure it in X and in Y, and take the average.
3. In the tool sheet, open **Calculate from a measured part**, type both sizes, then **Apply**.

Every operation using this tool is recalculated: generate the G-code again. The correction stays in your tool library, not in the project. It is written in the comment of each operation in the G-code.

- It applies if the tool was chosen from the library, not with manual settings.
- It is not used for drilling, chamfering, or toolpaths "on the line".
- In boring, it adds to the operation's **Diameter correction**: use only one of the two.
- If X and Y differ, the fault comes from the machine: the Ø correction will not make up for it.

### Choose the G-code format

Click **Machine**, then choose the **Format**:

| Format | For |
|---|---|
| **NaixonMotion** | the NaixonMotion board |
| **GRBL** | GRBL boards |
| **GCode ISO ARC mm** | other controllers, with G2/G3 arcs |
| **GCode ISO** | other controllers, straight lines only |

Each format is a Lua file. To adapt the start, the end or the tool change to your machine, see [Write your own post-processor](post-processors.md).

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
| **2D Pocket** | Clear out a shape | strategy: concentric, back and forth or adaptive; start, links, finish allowance |
| **Adaptive** | Rough out a pocket with limited cutter engagement | tool, step-down, finish allowance |
| **2D Profile** | Cut around or inside a shape | side, finishing, tabs, entry point |
| **Engraving** | Follow the line | depth |
| **Drilling** | One hole at the centre of each shape | pecking, chip breaking or single pass |
| **Boring** | Enlarge a hole to an exact diameter, in a helix | diameter, correction, existing hole, descent per turn, finishing |
| **Trochoidal** | Cut a slot in small loops, with a deep Z pass | slot width, step between loops, finishing |
| **Thread milling** | Mill a thread | nominal diameter, pitch, internal or external, hand |
| **Chamfer** | Break an edge with a V cutter | width, clearance |
| **Finishing** | Bring the floor and walls of a roughed pocket to size | tool, allowances left, number of laps |
| **Corner rest machining** | Finish the corners left by a larger cutter | smaller tool, stepover |

**Open pocket:** with **Back and forth**, the tool goes slightly past the part on the open sides. With another strategy, choose the **Part outline** in **Geometry → Open sides**.

![Open pocket, back and forth](images/toolpath.png)

### Pocket: start and links

These settings are in the **Passes** tab.

- **Pocket start** (concentric strategy): from the centre to the wall, or from the wall to the centre.
- **Keep tool down:** between two passes and between two levels, the tool moves through the area already machined instead of retracting. It still retracts if there is no way through or if the detour is too long.
- **Arc links:** a tangent S replaces the right angle between two passes. In back and forth against a wall, a **finish allowance** is needed.
- **Min. toolpath radius:** also rounds the corners of the passes themselves.

![Concentric pocket starting from the centre](images/pocket.png)

These options are on for new pockets; an older project keeps its toolpaths. Facing has them too, and a 2D profile with an arc entry can keep the tool down.

### Finishing: floor and walls apart

Roughing leaves a little material, and another operation removes it with its own tool and feeds.

1. In the pocket, **Passes** tab, click **Create the finishing**. The pocket keeps 0.2 mm on the walls and 0.15 mm on the floor (you can change this).
2. In the new operation, choose the tool and its feeds.

- **Floor:** a single pass, from the centre towards the walls, without touching them.
- **Walls:** one or more laps, entering and leaving in an arc. The last one is at size. The **spring pass** goes round again at the same size.
- **Cutting length:** if the tool is too short for the walls, they are done in several Z passes and a message says so.
- **Corners:** if roughing leaves a lot of material there, a message suggests a corner rework first.
- **Pocket changed afterwards:** a message appears in the finishing; **Take the roughing settings** brings it back in line.

With two different tools and no tool changer, the export creates one file per tool.

### Boring: a hole at the exact diameter

Choose circles larger than the tool. It descends in a helix, makes one flat turn at the bottom, then starts again wider if the hole is large.

- **Finishing:** with **radial stock to leave**, the last pass is made at full depth, at the exact diameter.
- **Diameter correction:** if the measured hole is 0.05 mm smaller than wanted, enter 0.05.
- **Existing hole:** give its diameter and the tool only machines the rest. It must be at least as deep as the bore.

### Trochoidal: a slot with a deep pass

The tool advances in small loops in a slot wider than itself. It always cuts a small width, which allows a large step-down.

![Trochoidal slot](images/trochoidal.png)

- **Position:** inside a drawn straight slot (its width is the drawn one), on a line, or outside or inside a contour.
- **Engagement:** the angle shown tells how much of the tool is in the material. It is 180° in solid material. Reduce the **step between loops** to lower it.
- **Suggested start in aluminium:** step of 5 to 10 %, width of 1.3 to 2 times the diameter. Begin with a modest step-down, then increase it.
- **Watch the entry:** the helical descent at the start cuts at full width.
- **Cutting a part free:** there are no tabs. Leave 0.2 to 0.5 mm at the bottom, or finish with a 2D profile with tabs.

## Simulate and export

- **Simulate** plays the toolpath. The bottom panel gives the estimated time and the lengths.
- **Material** shows the part being cut during the simulation. The slider goes forwards and backwards. What has not been touched keeps the stock colour. Tick **Toolpaths** to keep the paths on top.
- **Part only** hides the remaining stock and the offcuts as soon as their outline is cut. Tabs are hidden too. The box is greyed out if no contour cuts through the stock.
- **Compare to STEP** (projects with a STEP model) colours the simulated part: **green** = within tolerance, **blue** = material left, **red** = cut too deep. The field next to it sets the accepted deviation. The legend at the top of the view gives the surface concerned and the largest deviation. Before the end of the program, blue shows what is left to machine.

The comparison is made from above, on the simulation: it checks the program, not the real part (deflection, backlash, tool wear). Walls are checked with an extra margin on top of the accepted deviation: 0.1 to 0.2 mm on a 100 × 70 mm part, more on a large stock.
- After each calculation, NaixonCam looks for **rapid moves that go through material**. If there are any, they are listed in the **Messages** tab: click one to see the place, in red.

The simulation follows the shape of the chosen tool, seen from above. It does not show undercuts, thread flanks or the 4th axis. It knows nothing about clamps, the vice or the tool holder: a simulation with no warning does not replace checking your setup. On a large stock, details are coarser.
- Read the **Messages** tab: it points out settings to check.
- **Post-process** saves the G-code.
- The **Save** icon at the top writes to the open project file (`.json`). **Save the project as…** creates another one.

![Simulated part compared with the STEP model](images/compare.png)

## Control the machine

> Keep the emergency stop within reach. Run a first test without material.

![Machine page](images/machine.png)

**MACHINE → Configure** selects the controller. **Simulator** lets you try without a machine (NaixonMotion controller).

### NaixonMotion

Enter the IP address and port of the board, then **Connect**.

**Automatic tool change** (experimental, tested on the simulator only): with a linear magazine, the magazine and its script are written in NaixonMotion Config. Without a script, M6 pauses for a change by hand.

### GRBL

Choose a serial profile, then **Connect** and the USB port.

**Ignored G-codes** (Parameters → Machine): the codes NaixonCam does not send to the board, for example M6 and G43, which GRBL refuses. A file with several tools is refused if M6 is ignored.

### Run a program

1. **Machine home**, then bring the tool with the move buttons.
2. Set the work zero: **X0**, **Y0**, **Z0** or **Probing**.
3. **Start** runs the project G-code. **Open** loads another file.
4. **Pause** and **Stop** slow the machine down before stopping it. After a stop, **Resume at line** restarts with an automatic approach.

**Single block** waits for your go-ahead before each line.

While a program runs or is paused, the project is read-only.

**After a PC crash or a power cut** (experimental, tried in simulation only), NaixonCam offers to resume the interrupted program at the next start. It lists what to check first; nothing moves before the last button.

An opened file gives way to the project G-code as soon as you change the project and return to the Machine page.

### Custom buttons

The buttons under the manual command can be replaced with your own, up to 12, in G-code or as a Lua script.

- **GRBL:** one file per button (`.lua`, `.nc`, `.ngc` or `.gcode`), in a folder chosen in **Parameters → Machine**. The file name is the button name, and a number at the start gives the order: `01 Spindle ON.nc`. **Add examples** puts a few there.
- **NaixonMotion:** the buttons are written in NaixonMotion Config and stored in the board.

A line `-- confirm` (or `; confirm` in G-code) asks for a second click before running. Try each button in the air, with the tool up.

### Probing

With a plate on the stock, a setter fixed on the machine, or by touching off. With a fixed setter, Z0 is set on the table: the program must have its work zero at the **bottom** of the stock.

### Camera

A camera mounted next to the spindle helps to set the work zero and to align a cut with a print. MindVision cameras and ordinary USB cameras are supported; a fixed focus is recommended.

- **NaixonMotion:** the camera is set up and calibrated in NaixonMotion Config and stored in the board.
- **GRBL, FluidNC** (experimental, tried in simulation only): **Parameters → Camera**, on the PC or in a file made with grblConfig.

**Tool / Camera choice**, next to the jog buttons: **Camera** moves the machine so that the camera takes the place of the tool, **Tool** does the opposite. With **Camera**, X0 and Y0 are set at the cross of the image. Z is always set with the tool.

> This choice moves the machine: Z goes up first, then X, then Y.

### Fiducials: cut out a printed sheet

Fiducials are circles printed with the drawing. The camera finds them, and the program follows the print even if the sheet is not straight.

1. In the **MACHINING** tab, click **Fiducials**, then the printed circles in the drawing. Three are recommended. A fiducial is never machined.
2. Print at 100 %: a wrong scale is refused.
3. On the Machine page, home the machine, then click **Fiducials** under the view. Bring the first circle into the image and start the measurement. Z does not move.
4. Click **Apply the alignment**, set Z0 with the tool, then **Start**.

The G-code saved with **Post-process** is not aligned: only a program started from the Machine page is.

### Console

The console logs each command, the machine's reply and its state changes, to the millisecond. **Save** turns it into a text file to attach to a problem report. The desktop application also writes a log file every day: **Log folder** opens the folder. Nothing is sent.

### Feed

The **Feed** tab compares the actual feed with the programmed feed. The measurement can be saved to a CSV file.

### Maintenance

The **MAINTENANCE** tab counts the running hours of the axes and the spindle while NaixonCam is connected, and tells you when a maintenance job is due. Its logic analyser shows the inputs, outputs and axis moves over time, to about 50 ms.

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
| `E` | ellipse |
| `T` | trim (scissors) |
| `O` / `G` | offset / fillet |
| `X` | construction line |
| `Shift` | orthogonal line |
| `Ctrl+D` / `Ctrl+A` | duplicate / select all |
