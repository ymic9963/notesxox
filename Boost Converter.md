# Boost Converter
A step-up DC to DC converter. Typical schematic is shown below,
![power-switchmode6.gif](assets/power-switchmode6_1720601592631_0.gif)

Standard Boost convertor diagram.
![Boost_conventions.svg.png](assets/Boost_conventions.svg_1720601461031_0.png)

Boost converter timing diagram.
![Boost_chronogram.svg.png](assets/Boost_chronogram.svg_1720601488300_0.png)

## States
- On state,
	- Inductor magnetic fields builds up because of the current flow.
	- Voltage induced by the inductor is negative polarity to the source, and at max when the switch is initially closed.
	- Current reaches a constant state and therefore the inductor is a wire with zero voltage drop.
- Off state,
	- Inductor discharges through the diode.
	- Induced voltage changes polarity because the current is now leaving the inductor.
	- Now the output voltage is $V_{in} + V_{L}$.
	- Capacitor supplies all of the load current while the switch is closed.
- Equation: $V_{out} = \frac{1}{1 - D} \cdot V_{in}$.

## Resources
- [(PDF) Understanding Boost Power Stages in Switchmode Power Supplies](assets/slva061.pdf)
- [(PDF) Working with Boost Converters](assets/snva731.pdf)
