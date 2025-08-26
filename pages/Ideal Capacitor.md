# Ideal Capacitor
An ideal capacitor has parasitic inductance ([[ESL]]) and parasitic resistance ([[ESR]]).
![image.png](../assets/image_1726477296138_0.png)
Generally, larger cap ⇒ larger [[ESL]] and [[ESR]]. ESL affects the total impedance of the capacitor. At high freq. the capacitive reactance is very low, and the inductive reactance is very high, thus making the total impedance very low. The typical parasitic impedance of a capacitor is $1 nH$.

Leak R is the resistance of the dielectric because it's not a perfect inductor. It is sometimes ignored. It is a large R and a small G and has a greater effect at lower frequencies ([Source](https://resources.pcb.cadence.com/blog/2019-capacitor-self-resonant-frequency-and-signal-integrity)).

At the boundary between its Capacitive and Inductive behaviour, the capacitor forms an LC resonance circuit with itself (self-resonance). Before this point, it behaves as a capacitor, and after it starts behaving like an inductor which resists AC current. The Q factor is a ratio of $\frac{X_{C}}{ESR}$, and it reaches a minimum at this point. For optimal performance, operations should remain below this frequency.

### Sources
- [Role of Resonant Capacitors in Power Electronics](https://blog.knowlescapacitors.com/blog/role-of-resonant-capacitors-in-power-electronics)
- [Parasitic Inductance](https://eepower.com/capacitor-guide/fundamentals/parasitic-inductance/#)