# Design files

## Source files

The source files are in the `source` folder. They are plain text in a format called Partdown. They are made for the 3D Builds tool in Claude. They can be read in any text editor, and each size has a name and a short note.

Change the source files, not the exports.

| File | What it describes |
| --- | --- |
| `main.asm.txt` | The whole frame: two platforms, the distance setting and the distance bolts |
| `platform.asm.txt` | One platform with all its parts |
| `*.part.txt` | One part each, such as `deck.part.txt` or `bar.part.txt` |
| `build_it.tab.txt` | Materials, cutting, drilling and build steps |
| `try_it.tab.txt` | A moving scene of the frame in use |
| `*.test.txt` | The load cases listed in [docs/testing.md](../docs/testing.md) |

The source files use US spelling, so the centre bar is called `Center bar half` there.

### Sizes that are meant to be changed

These settings are at the top of `main.asm.txt`.

| Name | Meaning | Range | Default |
| --- | --- | --- | --- |
| `chair_width` | Chair width at the floor | 560 to 720 mm | 640 mm |
| `distance_step` | Distance setting, 25 mm for each step | 0 to 15 | 8, which is C1 |
| `first_left` | First fencer is left-handed | 0 or 1 | 0 |
| `second_left` | Second fencer is left-handed | 0 or 1 | 0 |

The strap slots do not move with these settings. After any other change, run every load case again and update the parts list and the assembly guide.

## Exports

The exports are in the `exports` folder. They are for other CAD programs and for workshops.

| Format | Use |
| --- | --- |
| STEP | Solid 3D models, to open or change in most CAD programs |
| DXF | Flat outlines, for a CNC router or for printing at full size |
| STL | The star nut and the end cap, for 3D printing if they cannot be bought. Bought ones are better, because printed threads wear |

An export is a copy from one moment. If an export and a source file differ, the source file is right.

Some parts are drawn in a simple form. The two glued layers of the deck and of the wheel stop are drawn as one piece. The screws, tee nut prongs and strap ends are left out. Lines that start with `// rough:` in the source files say where.

## Licence

The files in this folder are under `CERN-OHL-S-2.0`. See [LICENSE](../LICENSE).
