# RLC Circuits
- Consist of [[Resistors]], [[Inductors]] and [[Capacitors]].
- Depends on frequency $f$ of the supply.
- RLC means the components are in that order, with voltages $V_{R}$, $V_{L}$, and $V_{C}$.
- Resonant frequency, $\omega_{0} = 2 \pi f_{0}$.
	- Defined as the frequency at which the circuit is at a minimum (or purely resistive due to capacitive and inductive reactance being the same).
- Natural frequency, $\omega_{0} = \frac{1}{\sqrt{LC}}$.
	- Frequency of which the circuit still oscillates after the source has been removed.
	- Same as the resonance frequency of a lossless LC circuit (no R present).
- [[Damping Resistors]] are used to damp the oscillation (add power losses) if there is no driving AC source.
- Damping factor. $\zeta = \frac{\alpha}{\omega_{0}}$.
	- Units are neperrs or $Np$.

## Series
- The instantaneous current flowing through the loop is the same for each circuit element.
- Individual voltage drops are out of phase with each other.
    - $V_{R}$ is in phase with the current.
    - $V_{L}$ leads current by 90 degrees.
    - $V_{C}$ lags current by 90 degrees.
    - Therefore $V_{L}$ and $V_{C}$ are 180 degrees out of phase with each other.
- Using KVL, $V_{S} - V_{R} - V_{L} - V_{C} = 0$
    - Therefore the supply is $V_{S} = IR + L \frac{di}{dt} + \frac{Q}{C}$.
- Using a phasor diagram, the source voltage can be found with pythoagoras,
    - Eqn, $V_{S} = \sqrt{V_{R}^{2} + (V_{L} - V_{C})^{2}}$.
    - Using $V = IR$ or $V = IX$ the impedance and current can be found.
- Described as a second order circuit, therefore it can be described by a second order differential eqn.

## Parallel
- idk

## Other Configurations
- Other configurations exist because the RLC circuit is used to model certain scenarios.
    - See [Source](https://en.wikipedia.org/wiki/RLC_circuit#Filters)
- Can be in a configuration where it's essentially an LC filter with a dampening resistor.

## Uses
- Used as a bandpass filter.
- Used in oscillator circuits.

- [Wikipedia](https://en.wikipedia.org/wiki/RLC_circuit)
- [Electronics-tutorials](https://www.electronics-tutorials.ws/accircuits/parallel-circuit.html)
