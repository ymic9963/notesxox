# Electronics Design CLI Tools (EDeCT)
## Existing Software
- KiCAD PCB calculator
- Saturn PCB Design Toolkit
- And probably more

## Notes
- Create the following tools in C and open source them!
    - trace width calculator --> twc
    - via electrical characteristic calculator --> vecc
    - resistor colour code helper (and closest standard value ) --> rcch
    - electrical spacing helper --> esh
    - and more!!!!!!
- KiCAD already has a calculator for these things but i do not care
    - they don't exist as an open source project at the moment!!!
    - KiCAD plugin?
- Use Unity for testing.
    - CMock?
- Doxygen for documentation?
- A rust alternative?
- Notes for how to make a good one in [[Creating CLI Tools]].
- [Saturn PCB toolkit](https://saturnpcb.com/saturn-pcb-toolkit/)
- Crazy amount of calculators here, [Chemandy](https://www.chemandy.com/calculators/calculator-index.htm)

## Motivation
- Open source, community oriented toolset
- Better accuracy
- Can be used offline, too many online calculators
- Process for calculations is documented

## VECC
- Resources,
    - [Circuit Calculator](http://circuitcalculator.com/wordpress/2006/03/12/pcb-via-calculator/)
    - [ProtoExpress](https://www.protoexpress.com/tools/via-current-capacity-temperature-rise-calculator/)

## Impedance calculator?
- Characteristic impedance,
    - [For microstrip and stripline](https://www.protoexpress.com/blog/difference-between-microstrip-stripline-pcb/).
    - Is is the same as the resistance with resistivity calculation?

## Resistor helper (rezer)
- Help with ratios and finding the proper values to get as close to the ratio as possible
- Give closest standard values
- Put in colours to give value