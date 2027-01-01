# Write your own post-processor

A post-processor is a Lua file. NaixonCam computes the toolpaths and writes the motion lines (G0, G1, G2, G3). Everything else comes from the file: program start, operations, tool change, spindle, coolant, end.

Four formats are included: **NaixonMotion**, **GRBL**, **GCode ISO ARC mm** (G2/G3 arcs) and **GCode ISO** (straight lines only).

## Make your own

1. **MACHINING** tab, click **Machine**, then **Choose the folder…**.
2. **Copy the templates** puts the four included files there. An existing file is never replaced.
3. Copy one of them under another name and change `post.name`.
4. Edit it in a text editor and return to NaixonCam: the file is read again and the G-code recomputed.
5. Choose it in **Format**.

An error is shown with its line number, and no G-code is exported until it is fixed. Before machining, read the G-code and try it in the air.

The project keeps the name of the file, not its content: to open the project on another PC, copy the file too.

## Options

```lua
post = {
  name = "My shop",
  extension = "nc",       -- extension of the exported file
  decimals = 3,           -- 1 to 6
  line_numbers = false,   -- true: N10, N20…
  comments = true,        -- false: no comments
  -- arcs = true          -- true: always G2/G3; false: never; absent: the user chooses
}
```

## Functions in the file

| Function | Called | Values received |
|---|---|---|
| `program_start(p)` | at the start | `title`, `safe_z`, `operations`, `tools` (`number`, `name`, `diameter`) |
| `operation_start(o)`, `operation_end(o)` | for each operation | `number`, `name`, `title`, `type`, `tool`, `tool_name`, `diameter`, `rpm`, `feed`, `plunge`, `z_min` |
| `tool_change(t)` | for the first tool and each change | `number`, `name`, `diameter`, `title`, `previous`, `first`, `coolant_on` |
| `spindle_on(rpm, warmup)` | at start and when the speed changes | speed, wait in seconds |
| `spindle_off()` | by your file | |
| `coolant(mode)` | when the coolant changes | `"off"`, `"mist"`, `"flood"` |
| `program_end(p)` | at the end | same as `program_start`, plus `coolant_on` |
| `motion(line, m)` | for each motion line (optional) | the text, and `kind`, `x`, `y`, `z`, `f` |

`operation_start`, `operation_end` and `motion` are optional; the others are required.

## Functions provided

- `write("…")` adds a line. `$` lines (GRBL settings) are refused.
- `comment("…")` adds a comment in parentheses.
- `retract()` writes the move up to the safe Z.
- `fmt(value, 3)` writes a number without useless zeros.
- `settings`: `units` (`"mm"`; `"inch"` is reserved for later), `tool_changer`, `tool_table`, `arcs`, `safe_z`, `warmup`.

If `write` moves the machine (G53, G28, X, Y, Z…), NaixonCam then goes to X and Y first, at the height where you left it, then down. **So always leave the tool up**, and return to `G90` after a `G91`.

## Example: finish at the top of the machine

```lua
function program_end(p)
  write("")
  if p.coolant_on then coolant("off") end
  spindle_off()
  write("G53 G0 Z0")
  write("G53 G0 X0 Y0")
  write("M30")
end
```
