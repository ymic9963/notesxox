# Rectifier
Circuit which converts AC to DC. Also called an AC to DC converter. Information below is for single-phase rectification. Important to remember the voltage drop because of the rectification.

[rectifier.asc](assets/rectifier.asc)

## Inrush Limiting
It is common to have a method of limiting the initial large current flow through a rectifier; although some rectifiers can handle large surge currents. Simple solutions for this are thermistors and resistors, however more complicated solutions exist such as switching off the inrush through a [[MOSFET]] or a [[Relay]] are also common.

- [Inrush current limiter](https://en.wikipedia.org/wiki/Inrush_current_limiter)
- [Motor soft starter](https://en.wikipedia.org/wiki/Motor_soft_starter)
- [ESE Question](https://electronics.stackexchange.com/questions/197461/can-i-use-a-resistor-before-a-bridge-rectifier-to-lower-inrush-current)

Minimising power loss is important for inrush limiting, as well as sizing the limiting component correctly to withstand the power dissipation. Important to note that it reduces the output voltage.

## Half-wave Rectification
Only half of the wave is passed through. Usually a stepdown [[Transformer]] is used to stepdown the input voltage if it's HV.

$$
V_{rms} = V_{peak} / 2
V_{dc} = V_{av} = V_{peak} / \pi
$$

## Full-wave Rectification
Both positive and negative parts of the wave are passed through, therefore it gives a higher output voltage. It can be accomplished with a [[Diode Bridge]] or two diodes and a centre-tapped [[Transformer]].

$$
V_{rms} = V_{peak} / \sqrt(2)
V_{dc} = V_{av} = 2 \times V_{peak} / \pi
$$

## Smoothing
The next step after a rectifier is usually a [[Smoothing Capacitor]].
