## Description
- Equivalent Series Inductance (ESL) is the parasitic inductance present in every component due to its physical properties.
    - Any conductor, when electricity passes through it, has a magnetic field, and is therefore, self-inductive.
- The ESL is dependent (or proportional) to its physical size, via length to power planes, and signal path (return path).
    - This can be considered a "loop", and the cross sectional area of this loop affects the ESL.
    - Inductance of a via acts like an inductor in series with the capacitor parasitic inductance, which makes them add together.
    - Large electrolytic or tantalum capacitors have much higher parasitic inductance than small ceramic capacitors.
    - Even making the THT leads shorter, decreases ESL.
- Adding vias around the pads (ideally between the pads if there's space, to minimise the distance) can decrease the effective inductance area of the capacitor.
    - This is because the vias are being placed in parallel with each other, and parallel [[inductors]] have lower equivalent inductance.
    - This also substantially reduces the ESL value on each lead of the capacitor, giving a simple way to modify the self-resonant frequency created by parasitic inductance in the capacitor leads.
    - 0603 capacitor or smaller may not have sufficient space between the pads for the vias, so it’s mandatory that they be placed adjacent to the pad edges.
- ESL can also contribute to [[Voltage Ripple]], which is proportional to the ESL value.
- Large ESL values can also induce [[Signal Ringing]].

## Measuring ESL of a Capacitor
- Examining the Z vs. Freq. plot provided by the capacitor manufacturer,
- Using the knee point frequency in the formula below,
    - Knee point is when ESL and [[ESR]] are equal, and therefore X_{C} is almost 0.
    - Formula $f = \frac{1}{2 \pi \sqrt{ESL \times C}}$.

### Sources
- [How Capacitor Mounting Impacts Total Inductance](https://resources.altium.com/p/how-do-capacitor-mounting-structures-and-footprints-impact-total-inductance)
- [Understanding ESR and ESL in Capacitors](https://circuitdigest.com/tutorial/understanding-esr-and-esl-in-capacitors)
