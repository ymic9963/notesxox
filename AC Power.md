# AC Power
**Alternating Current**  

AC can be modulated signals, audio etc. but only one overall signal can actually exist at a time with multiple signals existing within one signal.

- [ESE Question](https://electronics.stackexchange.com/questions/149390/how-can-a-phone-wire-have-multiple-frequencies-at-once)
- [Wikipedia](https://en.wikipedia.org/wiki/Alternating_current)

For sinusoidal AC, $V_{RMS} = V_{peak} / \sqrt{2}$ or at the -3 dB point. $V_{RMS}$ shows the DC equivalent of producing the same power. In mains, $230 VAC$ is RMS, $V_{peak-peak}$ is 325 VAC. [Electronics Tutorials][].

See [[RMS]] for more calculations. 

## Mains Power
Mains AC is changing polarity at e.g. 60 Hz = 60 times per second at 230 VRMS (tolerance between 216.2V and 253.0V, or -6% to +10%). In residential homes (in the UK) it is common to have single-phase AC, whereas in more industrial high power applications three-phase is utilised.

It is said that neutral is at 0V but that's not entirely true, however it is considered that for desinging. Often the two AC lines are connected both to a rectifier with the Earth being used as the 0V reference point for the Y-caps. After rectification, the 0V reference is NOT Earth and is instead on the correct side of the rectifier.

See [[Mains Filter]].

Wiring,
- Live :: Brown or Red
- Neutral :: Blue or Black
- Protective Earth :: Yellow-green or Green

Some design considerations for Mains power is no copper planes should be used, and clearance should obey the [IPC-2221][] standard. Based on Table 6-1, the electrical conductors on a board with soldermask are of category B4, and with a 360V peak, the clearance should be minimum 0.8mm. Also see this [Altium article][altium].

[ipc-2221]: assets/ipc2221a.pdf
[electronics tutorials]: https://www.electronics-tutorials.ws/accircuits/rms-voltage.html

[altium]: https://resources.altium.com/p/using-an-ipc-2221-calculator-for-high-voltage-design
