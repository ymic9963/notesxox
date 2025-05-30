- Means **Electro-Magnetic Interference** and prevents products from passing **Electro-Magnetic Compliance (EMC)** tests.
- Originates from electromagnetic radiation.
- EMC (Electro-Magnetic Compatibility) describes how well electronic devices and equipment function when exposed to electromagnetic interference.
	- CE for Europe
[(PDF) Wurth Electronics - EMC Debugging on Flyback Converters](..\assets\WE_EMC_Debugging_on_Flyback_Converters.pdf)

## Causes
- Generation of high-freq. digital signals like those from MCUs.
- Analog signals have intrinsic noise.
- Power supply noise.
- Electromagnetic radiation emitted by other devices in the area.
- Motors can cause electromagnetic fields.
- Lightning strikes.
- Radio sources.
- Environmental factors

## Types
- **Conducted Emission (CE)**,
    - EMI that travels along the conductors of a PCB.
    - Can be mitigated through filters, ferrite beads, and suitable grounding.
- **Radiation Emission (RE)**,
    - Travels in space as EM waves.
    - To prevent, can utilise shielding, grounding and careful layout design.
- **Magnetic Coupling (MC)**,
    - Magnetic field produced by one  circuit causes a voltage in a nearby circuit.
    - To prevent, can utilise shielding, spacing, and twisted pair.

## Reducing EMI
- Shielding,
    - Surrounding sensitive components with a conductive material.
    - Metal enclosures, conductive coatings, metalized fabrics.
    - Must be connected to ground.
- Low-Z grounding.
- Filtering,
    - Uses [[Capacitors]] and [[inductors]].
        - EMI Filter Capacitors,
            - Essentially two capacitors in one which reduces [[ESL]].
            - [(PDF) EMI Filter and Decoupling Capacitors](..\assets\emi-filter-and-decoupling-capacitors.pdf)
    - Can be applied to both input and output signals.
- Careful layout design,
    - Optimal component arrangement.
    - Decreasing trace length.
    - Differential signalling.
([Source](https://www.nextpcb.com/blog/what-is-emi-and-emc-in-pcb))

[(PDF) PCB Design Techniques to Reduce EMI](../assets/Altium - PCB Design Techniques to Reduce EMI.pdf)
[(PDF) The Engineers’ Practical Guide to EMI Filters](\assets\the_engineers_practical_guide_to_emi_filters_-_web.pdf)