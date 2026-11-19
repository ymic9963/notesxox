# KiCad
Notes on [KiCad](https://www.kicad.org/).

- [KiCAD Library Convention (KLC)](https://klc.kicad.org/)
- [KiCAD Libraries Wiki](https://gitlab.com/groups/kicad/libraries/-/wikis/home)
- [Symbol pin types](https://gitlab.com/groups/kicad/libraries/-/wikis/Symbol-pin-types)
- [awesome-kicad](https://github.com/joanbono/awesome-kicad)
- [PcbDraw](https://github.com/yaqwsx/PcbDraw)
- [Stretch](https://github.com/JarrettR/Stretch)
- [pcb-timelapse](https://github.com/MrJamington/pcb-timelapse)
- [[Multi-board and Collaborative Projects]]
- [[KiCAD Plugins]]
- [[KiRI]]

## General Info
Can use custom design rules to override board constraints. Useful when routing high-speed signals.

## Setting Up KiCAD Environment
### Paths and Variables
- From KiCad project screen select `Preferences->Configure Paths`
- Change the path of `KICAD_USER_TEMPLATE_DIR` to point to `\ki-cad-libraries\template`
- Create two new variables:
    - `KICAD_USER_SYMBOL_DIR` pointing to `\ki-cad-libraries\symbols`
    - `KICAD_USER_FOOTPRINT_DIR` pointing to `\ki-cad-libraries\footprints\`
    - `KICAD_USER_3DMODEL_DIR` pointing to `\ki-cad-libraries\3dmodels\`

### Adding Symbol and Footprint Libraries
- From KiCad project screen select `Preferences>Manage XXXX Libraries`.
- Click `Add existing library to the table`.
- Select all files related to the selected library table and press OK.

## Shortcuts
### PCB Layout
- `X`: Wire
- `V`: Via
- `B`: Re-pour
- `U`: Select a trace, pressing it to follow the connections
- `F`: Flip item
- `R`: Rotate
- `+/PgUp/PgDn`: Switch F/B layers
- `H`: Change how much the other layers show
- `W`: Switch track width
- `CTRL-U`: Change units
- `N`: Change grid size
- `Home`: Fit on screen
- `D`: Drag footprint
- `G`: Drag trace
- `A`: Place footprint

### Schematic View
- `G`: Drag
- `X`: Select item, press to mirror item
- `A`: Add component
- `Q`: No connection
- `E`: Edit properties
- `R`: Rotate
- `Alt + Backspace`: Leave sheet
- `O`: Auto-arrange fields
- `C`: Unfold bus

## Settings
- `Preferences -> Preferences -> Common -> Editing -> First hotkey selects tool`: useful thing to select so that tool doesn't trigger just on selecting it. e.g. clicking the shortcut for the wire tool won't start the wire, just selects the tool.

### PCB Layout
- `Route -> Interactive Router Settings -> Remove redundant tracks`: used to e.g. allow connecting the top and bottom layer of a multi-pin through-hole.
- `Bottom right panel -> Selection Filter -> Locked items`: Select locked items on the board.
- `Preferences -> Common -> Accelerated Graphics -> No Anti-aliasing`: to make KiCAD run faster on slower systems.

### Schematic View
- For busses make sure to add an alias `File -> Schematic Setup -> Project -> Bus Alias Definitions` with all of the signals in that specific bus.
    - Use a label `L` with the bus name in curly brackets `{BUSNAME}` to signify where that bus belongs.

## Navigation
- `Arrow keys` to navigate schematic view.
- `CTRL + Arrow keys` to move faster.
- `SHIFT + Arrow keys` to scroll.
- `SHIFT + SCROLL WHEEL` moves up and down.
- `CTRL+ SCROLL WHEEL` moves left to right.
- `Left-> Right Selection` selects everything in the box.
- `Right-> Left` Selection selects everything touching the box.

## Contributing to the KiCAD Parts Libraries
- [Contribute](https://www.kicad.org/libraries/contribute/)
- [Libraries](https://gitlab.com/kicad/libraries)

Process,
    - Create a fork of the library locally. Maybe move the fork into the default KiCAD libraries to more easily manage it.
    - Create a branch for the change.
    - Create a merge request for the change in the original repo.


