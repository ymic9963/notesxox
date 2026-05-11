# Miller Effect
Explains the **Miller Capacitance** which is a type of [[Parasitic Components]].

Equation, $C_{Miller} = C (1 + A_{v})$.

This is the capacitance $C$ between the two nodes with voltage gain $A_{v}$. Miller capacitance is therefore the effective input capacitance experienced by the two nodes.

For [[MOSFETs]], once a nMOS is switched on, the falling drain voltage removes charge from the gate via $C_{dg}$, which can turn off the device. When it's switched off, the rising drain voltage can drive the gate slightly, and therefore turn the MOSFET slightly on.

([Source](https://electronics.stackexchange.com/questions/83712/gate-capacitance-and-miller-capacitance-on-the-mosfet))

- [Miller Effect](https://en.wikipedia.org/wiki/Miller_effect)
- [Miller Capacitance](https://www.geeksforgeeks.org/miller-capacitance/)
- [(PDF) Origins of the Miller Effect](assets/jmiller.pdf)
