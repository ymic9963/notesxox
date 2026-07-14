# Power Factor
Power factor (PF) is the real power divided by the apparent power. It is a measure of how power delivery efficiency and how much of the useful power (real power) is being delivered in comparison to the apparent power (total power). Ideally the ratio should be close to 1, which means the current and voltage are in phase, and this guarantees maximum power transfer.

## Equations
- Apparent power, $S = V_{RMS} I_{RMS} = I^{2}Z [VA]$
    - Total power 
- Real Power, $P = I^{2}R = VI \cos(\Phi)$ $[W]$
	- Does all the work in the circuit.
- Reactive power, $Q = I^{2}X = VI \sin(\Phi)$, volt-amperes reactive $[VAr]$
    - Does not do any work
	- The larger the phase angle, the greater the reactive power
- Phase angle $\Phi$ in degrees.
- Power factor, $PF = \cos(\Phi) = \frac {P}{S}$

## Power Triangle
The power triangle is derived using the power equations and the impedance triangle. Diagram is below,

![acp305.gif](assets/acp305_1727787284412_0.gif)

## PF Effect
The PF can afect the power delivery, and therefore the current draw from the power source. For example in a 240W load connected to mains, it means that it should draw 1A with a PF of 1. Howerver with a PF of 0.5 it would draw 2A, thus stressing the power source for unwanted reasons. This is evident with the equations below,

$I_{RMS} = \frac{P}{V_{RMS} \times PF}$
$I_{RMS} = \frac{240W}{240V  \times 1}} = 1A$ 
$I_{RMS} = \frac{240W}{240V \times 0.5} = 2A$ 

## Power Factor Correction
An issue arises when the output current from mains is only happening at the peak of the AC wave. This is because of the capacitor discharging a certain amount, allowing current to flow back to it. This is a problem because it means that the power factor of the device is not good since we don't have a sinusoidal current wave. Therefore the device is drawing much more current than it needs to, thus stressing the power source.

PFC is implemented to improve the power factor in a circuit. A common way this is done is to implement a [[Boost Converter]] Regulator after the rectifying stage (See Video below). This is a method of Active Power Factor Correction.

An inductive load causes a lagging power factor which increases the power losses. In this case we must execute a Power Factor Correction by adding a capacitive reactive component in parallel with the inductive load. This would reduce the phase difference between the voltage and current which in turn reduces the the power factor (the ratio of active to apparent power). The result from this process is that the power delivery of the circuit improves. ([Source](https://www.electronics-tutorials.ws/accircuits/power-factor-correction.html))

[(Video) Fixing the Full Bridge Rectifier’s Big Flaw - Active Power Factor Correction](https://www.youtube.com/watch?v=eI_LQWrQam4)
