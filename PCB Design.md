# PCB Design Notes
- Using [[KiCAD]].
- Use the [GitHub repository](https://github.com/labtroll/KiCad-DesignRules) to set the JLCPCB design rules.
    - Based on [JLCPCB Design Capabilities](https://jlcpcb.com/capabilities/Capabilities).
- Make sure to add both symbol and footprint libraries.
- Multiple online options for component files
    - [Ultra Librarian](https://www.ultralibrarian.com/)
- PCBs use the [FR-4](https://en.wikipedia.org/wiki/FR-4) material.
- [(PDF) Pin Name Abbreviations by Altium](assets/ls0001_pinabbreviation.pdf)

## Trace Width
- [Calculator](https://www.advancedpcb.com/en-us/tools/trace-width-calculator/)
- Inputs:
    - Current: Current Used
    - Thickness: 1 or 2 oz/ft2 copper, standard
- Optional Inputs:
    - Temperature Rise: 10 C, usually
    - Ambient Temperature: 25 C, room temperature
- Internal layers are inside the PCB, external are the outside layers.
- Normal signals can be between 7-12 mils.

## Vias
- [Via Calculator](http://circuitcalculator.com/wordpress/2006/03/12/pcb-via-calculator/)
- Inputs:
    - Finished hole diameter: 0.3 mm, from JLCPCB capabilities, 0.5 mm diameter
    - Plating Thickness: 20 um, taken from forums
    - Via Length: 1.6 mm, can be changed but it's the standard
- Optional Inputs:
    - Applied Current: 1 A, depends
    - Plating Resistivity: 1.9E-6, plated copper resisticity
- JLCPCB Drilling Capabilities,
    - 2-layer: 0.15 – 6.3 mm
    - Min. Via hole size/diameter: 0.15mm / 0.25mm
        - Via diameter should be 0.1mm(0.15mm preferred) larger than Via hole size.
        - Preferred Min. Via hole size: 0.2mm
        - Therefore preferred finished size is 0.2 + 0.15 = 0.35mm
    - Can only to through holes therefore via length is PCB length.

## Schematic Design Notes
- A schematic must be as clear as possible to the other person reading it.
- Text placement is important.
- Power connections go up to +ve voltages and down to -ve voltages or ground.
- Making neat schematics allows you (and the reader) to more clearly see common circuit designs.
- Group together functions when designing with an IC.
- Labels and symbol names should be uppercase so that they can stand out.
- Have decoupling close to the IC and not in a corner; this is to symbolise that they should be routed close.
- Make sure symbols and footprints are correct.
- For comms like UART, specify the direction of the signal in the label name, e.g. _ATMEGA_TX_CH340_RX_, _ATMEGA_RX_CH340_TX_.
- Think of how it will be read.
- Can have different reference designators for different pages of the schematic, e.g. R10x for page 1, R20x for page 2, etc.
- Use generic footprints.
    - Best to use a bigger one that a small one
- Show the specific component's rating on the schematic,
    - This could be,
        - the lowest required voltage rating to a capacitor.
        - resistor tolerance.
        - crystal frequency.
        - etc.
- Don't put Ground and Voltage on pins that can be reversed, e.g. first and last!
- Add schematic information like designer name, date, etc.
- Group either functions or modules in different pages of a schematic.
- Don't use SI units and use only the prefix with no spaces, e.g. 1 uF -> 1u,
    - Also replace the decimal point with the prefix for readability, e.g. 4.7k -> 4k7.
- [Rules and guidelines for drawing good schematics](https://electronics.stackexchange.com/questions/28251/rules-and-guidelines-for-drawing-good-schematics)
    - [PDF of link above](assets/Schematic-style-EE-stackexchange.pdf)

## PCB Layout
- Prioritise power traces over all other signals. Exception only for differential or high-speed signals.
- [[Stitching Vias]]
- Right angled PCB traces not really a problem anymore but I guess avoid them anyway. See [Right-angle PCB Traces: It’s Time to Kill the Myths](https://www.nwengineeringllc.com/article/right-angle-pcb-traces-its-time-to-kill-the-myths.php).
- Remember to length match high-speed lines.
- Be careful with [[Ground Loops]]
- Try to understand the path the current would take in every scenario.
    - See [[Current Loops]].
- Place [[Decoupling Capacitors]] and [[Bulk Capacitors]] as close to the chip as possible.
    - Also, route capacitors to pin directly and not through another pin.
- Try to have inputs and outputs on either side.
- Make sure track width and via amount is correct.
- Make sure silkscreen is visible.
- Test pads should be inline with signals as best practice.
    - If not it means you have an antenna.
- Make sure high speed signals have a ground plane below them for the return path and do not overlap other signals.
- Keep analogue and digital traces separate to reduce noise affecting the digital signals.
- Place vias in a grid to avoid hotspots.
- Can have ground place and ground vias around noise-sensitive traces.
- Placing components well makes routing much easier!
- If sensitive traces need to be crossed over, do it perpendicularly with ground vias around the crossing point.
- Power traces should be as wide as possible, within reason.
- Try to group the components together before connecting every sub-circuit together.
- Good read on high-power [PCB layout, Role of PCB Trace Current Capacity in Design](https://www.protoexpress.com/blog/trace-current-capacity-pcb-design/).

### High Speed Design Considerations
([Source](https://youtu.be/BlHLmQ2HO1w?si=EK5CdigrbYWCSKmP))
- Ensure the required trace impedance by keeping the correct width, gap, and clearance when routing.
- Use waves to length match from via to via.
- Make sure waves are not narrow and are spread apart enough so that crosstalk doesn't happen.
- Make sure signals are routed on the same layers by the same amount.
- Remember vias are a part of the trace length.
- Keep signals of the same group together and don't split them.

## Stackup
- Use even numbered stack ups!
- SIG+PWR/GND/GND/SIG+PWR
    - Great for high speed digital signals due to return path.
- GND/SIG+PWR/SIG+PWR/GND
    - Provides shielding.
    - Crosstalk more propable.
- SIG/GND/PWR/GND.
- [How to Design and Fabricate the Best 4 Layer PCB Stackup with Altium Designer](https://resources.altium.com/p/4-layer-pcb-stackup)

## Routing Types
- Maze routing.
    - Route like a maze.
- X-Y routing.
    - X-direction one layer, Y-direction another layer.
- Manhattan routing.
    - Shortest distance, use a lot of vias.
([Source](https://www.terratel.eu/routing-methods.html))

## Links
- [How to generate gerbers and drill files in KiCAD 7 (JLCPCB)](https://jlcpcb.com/help/article/362-how-to-generate-gerber-and-drill-files-in-kicad-7)
- [PCB Design, Simulation, and Analysis: Which Tools to Use](https://www.nwengineeringllc.com/article/pcb-design-simulation-and-analysis-which-tools-to-use.php)

## Considerations
[[Impedance Matching]]
[[Crosstalk]]
[[Signal Ringing]]
[[Current Return Path]]
[[Thermal Management]]
[[Transmission Lines]]
