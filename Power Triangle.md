# Power Triangle
Diagram,
![acp305.gif](assets/acp305_1727787284412_0.gif)

- Real Power, $P = I^{2}R = VI \cos(\Phi) [W]$
	- Does all the work in the circuit.
- Reactive power, $Q = I^{2}X = VI \sin(\Phi)$, volt-amperes reactive $[VAr]$
	- Does not do any work
- Apparent power, $S = I^{2}Z$, $[VA]$
- Phase angle $\Phi$ in degrees.
	- The larger the phase angle, the greater the reactive power
- Power factor, $\cos(\Phi) = \frac {P}{S} = \frac {W}{VA} = PF$
- Max power transfer will occur when the voltage and current are in phase.

## How to use
- Find the Resistance and Reactance of the circuit to find the [[Impedance]] using the formula.
- Find the power factor and phase angle.
- Find the current consumption.
- Find PQS.
([Source](https://www.electronics-tutorials.ws/accircuits/power-triangle.html))

## Power Factor Correction
An inductive load causes a lagging power factor which increases the power losses. In this case we must execute a Power Factor Correction by adding a capacitive reactive component in parallel with the inductive load. This would reduce the phase difference between the voltage and current which in turn reduces the the power factor (the ratio of active to apparent power). The result from this process is that the power delivery of the circuit improves. ([Source](https://www.electronics-tutorials.ws/accircuits/power-factor-correction.html))
