# Mains Power
- UK Mains: 230Vrms, 50 Hz, -6% to +10% tolerance
- Cyprus Mains: 230Vrms, 50 Hz
- US Mains: 120Vrms, 60 Hz

([Wikipedia](https://en.wikipedia.org/wiki/Mains_electricity_by_country))

In residential homes (in the UK) it is common to have single-phase AC, whereas in more industrial high power applications three-phase is utilised.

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
