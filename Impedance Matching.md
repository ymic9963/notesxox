# Impedance Matching 
[[Impedance]] matching ensures efficient and accurate signal transmission between different components. This means, max power transfer, minimal signal reflections (ringing), preserved signal integrity. It refers to the technique of of adjusting the impedance of a transmission line to match the impedance of the source or load.

At high freq. traces act more as components, with different characteristics at different points. IPC defines a high-speed signal as one when the rise and fall time of a signal is fast enough that the signal can change from one logic state to the other in less time than it takes for it to travel the length of the conductor and back.

Can use an electronics tool to find the correct trace properties for impedance matching.
- [JLCPCB tool](https://jlcpcb.com/pcb-impedance-calculator/)
- [Si9000](https://www.polarinstruments.com/products/si/Si9000.html)
 
Sometimes manufacturers have preset impedance values, e.g. USB: differential 90 Ohms.

Impedance-controlled lines must have a reference layer, typically using adjacent ground or power layers as reference. The purpose of the reference layer is to provide a return path for the signal and act as electromagnetic shielding. Thus, the reference layer must be poured with solid copper.

## Design Considerations
- Impedance of the traces depend on,
    - **Width** of the copper traces.
        - Inversely proportional , narrow line = high Z.
    - **Thickness** of the copper traces.
        - Inversely proportional , thin copper = high Z.
    - **Dielectric constant**,
        - Inversely proportional , low diel. const. = high Z.
    - **Dielectric layer thickness**,
        - Directly proportional, thicker the diel. layer = high Z
    - **Solder mask thickness**,
        - Inversely proportional , thick mask = high Z.
    - **Line spacing**,
        - Directly proportional, large spacing = high Z.

## Impedance Line Type (Outer Layer)
- Single-ended,
    - Standalone trace.
- Differential pair,
    - Two parallel traces of equal length.
- Coplanar, Single-ended,
    - One trace surrounded by a copper plane with via fencing.
- Coplanar, Differential pair,
    - A differential pair surrounded by a copper plane with via fencing.

### Sources
- [PCB Directory](https://www.pcbdirectory.com/community/what-is-impedance-matching-in-pcbs)
- [Circuit Digest](https://circuitdigest.com/article/understanding-impedance-matching-in-pcb-design-with-example-and-calculation)
- [JLCPCB](https://jlcpcb.com/blog/understanding-impedance-matching-for-high-speed-pcb-designs)
- [CampTech II](https://camptechii.com/the-importance-of-impedance-control-in-pcb-design-and-how-to-avoid-signal-integrity-problems/)
- [Cadence](https://resources.pcb.cadence.com/blog/2024-determining-the-impedance-of-a-circuit-and-how-it-affects-your-pcb)
- [Causes of ringing in a PCB](https://electronics.stackexchange.com/questions/152030/causes-of-ringing-in-a-pcb)
