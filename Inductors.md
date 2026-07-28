# Inductors
Notes on inductors

Used to introduce inductance into a circuit which opposes the change of current flow. Even a trace or a wire can have some amount of inductance due to the current flowing through it. In inductors the voltage leads the current by 90 degrees and they are sometimes called a choke.

Usually a loop of wire tightly wrapped around a core, which can be air, iron, ferrite, or a variable core. As soon as current flows through an inductor, the induced emf opposing (back emf) the applied voltage is maximum, due to the rate of change being maximum. It also opposes the current flow and inductor current slowly increases until it is constant and maximum, which is also called saturated. At the same time the induced emf (or voltage across the inductor) slowly decreases and reaches zero when the current is constant. When the emf is induced in the same circuit of the current flow, then the effect is called self-induction.

There is also the effect of Mutual Induction which is when the emf is induced in an adjacent coil.


## Equations
- Equation, $V_{L} = -L \frac {di}{dt}$.
	- Number of turns $N$.
    - Cross-sectional area in $A [m^{2}]$.
	- Flux $\Phi [Wb]$, in Webers.
	- Permeability of the core $\mu$.
	- Length of coil $l$.
	- Rate of change of the current $\frac {di}{dt}$.
- Electromotive force (emf) equation, $\epsilon = - \frac{d \Phi}{d t}$.
	- If the the rate of change of current is 0, then there will be no emf produced.
	- Voltage across the inductor $V_{L}$ is sometimes called emf and vice versa.
- Energy stored, $W = \frac {1}{2} L i^{2}$.
	- Energy is stored in the magnetic field.
- Self inductance of a coil, $L = N \frac {\Phi}{I}$,
	- Number of turns $N$.
	- Magnetic flux $\Phi$.
	- Current $I$.
	- Also called magnetic flux linkage.
- Mutual inductance between two coils, $M = \frac{\mu_{o} \mu_{r} N_{1} N_{2} A}{l}$.
	- On the same core $M = \sqrt{L_{1}L_{2}}$.
- Coupling factor $k = \frac{M}{\sqrt{L_{1}L_{2}}}$.
- In series, $L_{T} = L_{1} + L_{2} + ...$
	- When the inductors are cumulatively coupled, $L_{T} + M_{12} + M_{21}$ where the two Ms represent two conductors having influence on each other.
	- When the inductors are differentially coupled, $L_{T} - M_{12} - M_{21}$.
- In parallel, $\frac{1}{L_{T}} = \frac{1}{L_{1}} + \frac{1}{L_{2}} + ...$,
	- Two Parallel Aiding Inductors, $L_{T} = \frac{L_{1}L_{2} - M^{2}}{L_{1}+ L_{2} - 2M}$
	- Two Parallel Opposing Inductors, $L_{T} = \frac{L_{1}L_{2} - M^{2}}{L_{1}+ L_{2} + 2M}$.

## Uses
- [[RL Circuits]]
- [[RLC Circuit]]
- [[DC to DC Converter]]

[LibreTexts](https://phys.libretexts.org/Bookshelves/University_Physics/University_Physics_(OpenStax)/University_Physics_II_-_Thermodynamics_Electricity_and_Magnetism_(OpenStax)/14%3A_Inductance/14.03%3A_Self-Inductance_and_Inductors)
[Electronics Tutorials](https://www.electronics-tutorials.ws/inductor/inductor.html)
[(Video) How INDUCTOR's work & How to make your own](https://youtu.be/d-E12DlzGGc?si=Eu02Cm_S2OFmZVes)

https://coil32.net/
https://toroids.info/
