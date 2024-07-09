## Decoupling and Bulk Capacitors
- **Bulk** Capacitors Used to store charge for a steady voltage supply in the circuit. Due to different amounts of current being drawn at different times per second.
- **Decoupling** Capacitors send these high frequency changes (noise) to GND and therefore remove [[Circuit Noise]].
	- Placed as close as possible to the component being decoupled.
- Usual combos include 1 uF, 100 nF, 10 nF etc.
- [Source](https://www.reddit.com/r/electronics/comments/q8piq/why_do_many_boards_have_capacitors_tied_between/)
- Usually rated for double the voltage rail, e.g. Vcc = 5 V, Decoupling Cap. = 1 nF, 10 V.
	- This is to have enough headroom to handle spikes.
	- And for [DC Biasing](https://community.infineon.com/t5/Knowledge-Base-Articles/DC-Bias-characteristics-of-Multilayer-Ceramic-Capacitor-MLCC/ta-p/250035#.) where the capacitance changes based on the inputted voltage.