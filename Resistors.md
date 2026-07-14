# Resistors
You know who it is!

Larger resistors can cause EMC issues; think of how an antenna is an unconnected wire with high impedance.

**Conductance** is reciprocal of resistance (i.e. a resistor in parallel) and measured in Siemens, units S. Measures the ease at which current passes.

The smaller the resistor, the smaller the voltage drop across it.

## Equations
The voltage divider equation $V_{o} = V_{i} \times \frac{R_{b}}{R_{t} + R_{b}}$ can be rearranged to $R_{b} = R_{t} \times \frac{V_{o}}{V_{i}-V_{o}}$.

If you want a pot down that has a parallel equivalence to a resistor value and a specific ratio ($R_{t} = x$ and $R_{b} = y$),
$$
R_{x||y} = (\frac{1}{x} + \frac{1}{y})^{-1} = q
Ratio = \frac{y}{x + y} = V_{o} / V_{i} = r
$$
then by rearranging and equating the equations above,
$$
x = q / r = R_{t}
y = rx / (1 - r) = q / (1 - r) = R_{b}
$$

## Usage
- [[Current Limiting Resistors]]
- [[Shunt Resistors]]
- [[Current Sense Resistors]]
- [[Terminating Resistors]]
- [[RTD]]
- [[Thermistor]]
- [[Damping Resistors]]

