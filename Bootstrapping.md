# Bootstrapping
Uses a circuit to create a bias when driving the high-side FET (for switching regulators).

When the low-side FET is on and high-side FET is off, the capacitor charges. When the high-side FET is on and low-side FET is off, the capacitor discharges usually through a pin. Diode prevents the current flow from going back. This helps with inrush currents.

To find the value of the bootstrap cap, first find the gate capacitance with, $C_{g} = \frac{Q_{g}}{V_{Q1g}}$, where $V_{Q1g} = V_{DD} - V_{diode}$. Then use, $C_{boot} \ge 10 \times C_{g}$. Also mentions how the input capacitor value selection is based on the bootstrap capacitor selection, $C_{VDD} \ge 10 \times C_{boot}$.

[(PDF) Bootstrap Circuitry Selection for Half-Bridge Configurations](assets/slua887a.pdf) - More equations here for boot resistor, diode, etc.

Placing the boot resistor after the diode can be used to slow down high-side FET turn on which reduces [[Signal Ringing]].

[(PDF) Controlling switch-node ringing in synchronous buck converters](assets/slyt465.pdf)
