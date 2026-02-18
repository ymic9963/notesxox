# Operational Amplifiers (Op-Amps)

Operational amplifier output is $V_{out} = A (V_{in+} - V_{in-})$. The open loop gain is $A_{ol} = \frac{V_{out}}{V_{in+} - V_{in-}}$ and it is obtained when no feedback is used in the circuit. ([Source](https://developerhelp.microchip.com/xwiki/bin/view/products/amplifiers-linear/operational-amplifier-ics/introduction/open-loop-gain/)).

The input impedance to the Op-Amp is infinite, therefore in theory no current will through its input. The power rails for powering the Op-Amp also limit the minimum and maximum output to those two voltage values. If an Op-Amp reaches these rail values very closely, it is called a Rail to Rail Op-Amp.

If using feedback to the positive input, it is called Positive Feedback, and to the negative it is called Negative Feedback. For stability, negative feedback is used, and positive feedback usually just gives a digital output so it it mostly used in comparator applications. From the output equation, if $V_{in-}$ reduces, then the output increases, which in turn increases the negative feedback to the negative input, therefore the Op-Amp constantly stabalises its output when using negative feedback. Because of this, at infinite gain, it means that $V_{out} / A = V_{in+} - V_{in-} = 0$, therefore $V_{in+} = V_{in-}$.

Gain of the Op-Amp is affected by frequency, but with negative feedback the bandwidth can be increased.

## Non-Inverting Amplifier
Using a voltage divider as negative feedback means that at $V_{in-} = V_{out} \times \frac{R_{1}}{R_{1}+R_{2}}$, and at infinite gain, $V_{in-} = V_{in+}$. In this case $V_{in+}$ is the input to the amplifier, and because gain is the ratio of output and input, this means that $Gain = \frac{V_{out}}{V_{in}} = \frac{V_{out}}{V_{out} \times R_{1}}{R_{1}+R_{2}} = 1 + \frac{R_{1}}{R_{2}}$. The open loop gain is so large that it can be ignored.

[(ESE) Non-inverting Op-Amp formula proof](https://electronics.stackexchange.com/a/343052)

## Inverting Amplifier
Equation $Gain = \frac{-R_{2}}{R_{1}}$

## Buffer
An Op-Amp as a buffer can either be a voltage buffer or a current buffer. It converts a voltage from a high output impedance circuit into an identical voltage with low impedance. When it has unity gain, it is called a followers. A buffer is useful when a signal that is sensitive to any load needs to be safely loaded.([Source](https://en.wikipedia.org/wiki/Buffer_amplifier#Voltage_buffer))

## Integrator and Active LP Filter Op-Amp Configurations
[Integrator](https://www.electronics-tutorials.ws/opamp/opamp_6.html) and the [Active LP Filter](https://www.electronics-tutorials.ws/filter/filter_5.html) are the exact same configurations. Maybe values can be different? Difference between them is that in the Integrator the input is a Square Wave whereas in the Active LP filter the input is a sinusoidal wave.

## Resources
[(PDF) Op Amps For Everyone](assets/op_amps_everyone.pdf)
[Loop Gain and its Effect on Analog Control Systems](https://www.analog.com/en/resources/technical-articles/loop-gain-and-its-effect-on-analog-control-systems.html)
[Open Loop Gain](https://en.wikipedia.org/wiki/Open-loop_gain)
[(Video) The Ultimate Component: OpAmp (ElectroBOOM101 – 013)](https://youtu.be/OSCKBmkrH_g)
[Barkhausen stability criterion](https://en.wikipedia.org/wiki/Barkhausen_stability_criterion)
