# EMI 
Means **Electro-Magnetic Interference** which originates from electromagnetic radiation.

Prevents products from passing **Electro-Magnetic Compliance (EMC)** tests which describe how well electronic devices and equipment function when exposed to electromagnetic interference. This test is included in the CE mark for Europe.
 
[(PDF) Wurth Electronics - EMC Debugging on Flyback Converters](assets/WE_EMC_Debugging_on_Flyback_Converters.pdf)
[(PDF) Wurth Electronics - EMI Shielding & Grounding Solutions](<assets/EMI Shielding & Grounding Solutions.pdf>)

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
	- Uses [[Capacitors]] and [[Inductors]].
		- EMI Filter Capacitors,
			- Essentially two capacitors in one which reduces [[ESL]].
			- [(PDF) EMI Filter and Decoupling Capacitors](assets/emi-filter-and-decoupling-capacitors.pdf)
	- Can be applied to both input and output signals.
- Careful layout design,
	- Optimal component arrangement.
	- Decreasing trace length.
	- Differential signalling.
	  ([Source](https://www.nextpcb.com/blog/what-is-emi-and-emc-in-pcb))

### Example
([Source](https://youtu.be/Lf51sx6sC0I?si=_WqEpab_ayYfUOKv))
- Increase input capacitance to improve low frequency response. Usually electrolytic capacitors are used for this.
- Move capacitors closer to FET or switching node to reduce the loop area. This improves high frequency response.
- Add multiple input capacitors to minimise ESL and ESR of single cap since they will be in parallel.
- Add an LC filter before the input capacitors (inline with the power) and maybe reduce the input capacitor amount. This greately improves the high frequency response.
- Common mode noise usually dominates high frequencies whereas differential noise dominates low frequencies.
- Put an MLCC after the electrolytics to reduce frequency response. Check the capacitor frequency response for this. If there are resonant peaks then change the value. Adding multiple MLCCs of different values don't improve it by much.
- Add a common mode choke (CMC).
	  
[(PDF) PCB Design Techniques to Reduce EMI](<assets/Altium - PCB Design Techniques to Reduce EMI.pdf>)
[(PDF) The Engineers’ Practical Guide to EMI Filters](assets/the_engineers_practical_guide_to_emi_filters_-_web.pdf)
