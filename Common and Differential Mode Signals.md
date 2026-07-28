# Common and Differential Mode Signals

## Differential Mode
- Wires carry voltage signals which are equal in magnitude but opposite in polarity.
- Output corresponds to the difference between the two signals, therefore it would be an output twice as large.
- Instantaneous sum of  signals should always give zero.
- Commonly used in twisted-pair configurations.
	- The opposite current polarities, assuming they are equal, will produce equal and opposite magnetic fields that cancel each other out.
	- They should also be identically wound.
- Examples include [[USB]].

## Common Mode
- Voltage is equal in magnitude and polarity in both wires.
- Instantaneous sum of signals would be non-zero.
	- Meaning the instantaneous subtraction should be zero, so it shouldn't even exist in the signal.
- Usually the unwanted signal because it carries no information.
- Common-mode signals (or current) accounts for the minor differences between expected and actual current through a load.
- Another definition,
	- If we have two conductors, the current that flows on both conductors in the same direction is the common-mode current.

### Common Mode Noise
- Noise caused by the common-mode currents that flow in the same direction.
	- Could be the two op-amp inputs, data lines, or pos/neg wires to a load.
- Ideally there should be zero common mode noise.
- Path taken by the common-mode current is usually through the parasitic capacitance.
- Usually use [[Ferrite Beads]] or ferrite chokes (on the driver side) to create a high impedance to the common mode signal.
- Can be caused by,
	- Differential pairs that don't switch at exactly the same time, therefore the difference between them is not 0.
	- Outside interference.
- Important if EMC testing is something to consider,
	- Common to use a commercial RF probe, e.g. TBCP1 with a LISN.
- In terms of AC power, common mode noise is the noise signal between the neutral and ground.
	- Not to be confused with normal mode noise which is between the live and neutral.
- Choosing components like op-amps with a high Common Mode Rejection (CMR) Ratio helps deal with this type of noise.
![image.png](assets/image_1741105080722_0.png)

### Sources
- [(PDF) UNDERSTANDING COMMON MODE NOISE - Pulse](assets/Pulse-Power-BU-Understanding-Common-Mode-Noise.pdf)
- [(PDF) A Survey of Common-Mode Noise - TI](assets/slla057.pdf)
- [(PDF) Differential and Common Mode Noise - Murata](assets/26to30.pdf)
- [(PDF) The Engineers’ Practical Guide to EMI Filters](assets/the_engineers_practical_guide_to_emi_filters_-_web.pdf)
- [Differential Signalling](https://en.wikipedia.org/wiki/Differential_signalling)
- [Common-mode Signal](https://en.wikipedia.org/wiki/Common-mode_signal)
- [What is "common-mode" noise?](https://electronics.stackexchange.com/a/601074)
