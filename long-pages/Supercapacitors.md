# Supercapacitor
- A **supercapacitor** or an **ultracapacitor** is a high capacity capacitor that bridges the gap between electrolytic capacitors and rechargeable batteries.
- Do not use a conventional dielectric, the use electrostatic double-layer capacitance and electrochemical pseudocapacitance (idk what these mean).
- Can use ICs like the BQ25173 or LTC4415 to charge them with the supply rail of the device its functioning as a backup power source for.
- If using batteries of 2.7 or 2.45 V, something like the LTC4425 is a good choice.
- To check how long they need to be on for use,
	- Time to discharge $t = RC \ln{\frac{V_{s}}{V_c}}$. Where $R = I_{system} / V_{source}$.
	- This is sufficient equation to model a circuit, usually the impedance in the circuit will change but this works.
- When using a charging IC like the BQ25173 , it usually limits the current therefore to find the charge time, use the equation $I = C \frac{dV}{dt}$.
	- Integrate and rearrange to get $V = \frac{I}{C}t$, with $I$ and $C$ being constant, a linear line up to $V_{max}$ is observed when plotted.
	- Time taken to charge is therefore $t = CV_{max}/I_{limit}$.

### Charging Supercaps
- To charge it's common to use an IC for it like the [BQ25173](https://www.ti.com/lit/ds/symlink/bq25173.pdf).

- [(PDF) Charge Control Methods for SuperCapacitors](..\assets\AVX-Charge-Control-Methods-SuperCapacitors.pdf)
- [(PDF) How to Quickly and Safely Charge Supercapacitors](..\assets\sluaao7.pdf)
- [(PDF) The Engineer’s Guide to Replacing Batteries with Supercaps](..\assets\The Engineer’s Guide to Replacing Batteries with Supercaps.pdf)
- [Supercapacitors](https://en.wikipedia.org/wiki/Supercapacitor)
- [(XLSX) Supercap Discharge Time Helper Spreadsheet](..\assets\supercap-charge-discharge-time.xlsx)