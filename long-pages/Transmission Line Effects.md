# Transmission Line Effects
Transmission line effects can affect **Signal Integrity**. Considerations must be made about what signals are expected and at what speeds to minimise these effects.

A **general rule** is if the length of the line is greater than the 10% of the wavelength of the highest spectral content ($\lambda = \frac{c}{f}$, $L > 0.1 \lambda$), then the trace exhibits transmission life effects. Another method that is used to determine if there are transmission line effects, is if the propagation delay is more than 25% of the signal rise time ($\tau > 0.25 \times t_{r}$) ([Source](https://www.hwe.design/theories-concepts/transmission-line-effect)).

To calculate the frequency of the highest spectral content, it is 0.35 divided by the rise time, $f_{rise} = 0.35 / t_{rise}$ ([Source](https://www.signalintegrityjournal.com/blogs/12-fundamentals/post/853-back-to-basics-bandwidth-and-rise-time)). You can also do $f_{rise} = 1/t_{rise}$ , and then use a wavelength calculator to get the approximate wavelength.

When the frequency or trace length of an electrical signal surpasses a certain threshold, the signal on a conductor begins to exhibit transmission line effects. At this point, voltage and current are treated as travelling waves, and factors such as wave speed, signal integrity, and trace impedance become dependent on the characteristics of the transmission medium.

A trace is long if the round trip propagation time (to the load and back) is comparable to the signal rise time in the circuit.

Effects include, [[Signal Ringing]] and [[Crosstalk]].

## Sources
- Impedance mismatches causing reflections - this is mainly on long traces.
- [[Parasitic Components]] which can affect both long and short traces. This also encompasses the capacitive coupling two traces can have between each other.

## Fixes
- Add series [[Terminating Resistors]] at the outputs if their impedance is very low. This would create [[Impedance Matching]].
- Match the lengths of the traces which is also [[Impedance Matching]].
- Decrease the board thickness so that the GND plane is close to the signals.
- Keep the traces as short as possible so that the rule described above is obeyed.
- Place stitching vias so that the current has a good return path.

## Issues
- Increased [[EMI]], which in turn causes noise and interference. This can radiate across the ground plane
- Increased current flow.
- Decreased performance due to the lag caused by the settling time.
- Increased component stress.
- Bit errors and data corruption.
- Timing errors.
- Signal overshoots and undershoots.

[(PDF) Transmission-Line Effects Influence High-Speed CMOS](..\assets\AN-393-D.PDF)
[3 Simple Tips To Improve Signals on Your PCB - A Big Difference, by Robert Feranec](https://youtu.be/CDJn-35W8sg?si=C8BohEjCCA3Q2Kov)