# Operational Amplifiers (Op-Amps)
- Operational amplifier output $V_{out} = A (V_{in+} - V_{in-})$.
- Open loop gain $A_{ol} = \frac{V_{o}}{V_{E}}$ where $V_{E} = V_{in+} - V_{in-}$.
	- It is obtained when no feedback is used in the circuit. Normally feedback is added to keep the gain of the circuit to a more useable amount.  ([Source](https://developerhelp.microchip.com/xwiki/bin/view/products/amplifiers-linear/operational-amplifier-ics/introduction/open-loop-gain/))
- Loop gain $\beta A$.
- Closed loop voltage gain, $A_{fb} = \frac{A_{ol}}{1 + \beta A_{ol}}$.
    - This implies that when the loop gain $\beta A = -1$ (unity loop gain and phase of $-180 \degree$), the system has infinite gain (instability). Also called the [Barkhausen stability criterion](https://en.wikipedia.org/wiki/Barkhausen_stability_criterion), where the circuit will sustain steady state oscillations only at frequencies which give, unity absolute loop gain unity ($|\beta A| = 1$), and phase shift around the loop is zero or an an $n$-integer multiple of $2\pi n$.
    - Due to $A_{ol}$ usually being very high, the closed loop gain can be approximated by $A_{fb} = 1/\beta$.
    - Error is a function of how large the $\beta A$ term is.
    - In near unity the "1 +" in the denominator is significant.
- The difference between the close loop curve and open loop curve is $\beta A_{0}$ or on the log scale is $\log{\beta A_{0}}$.
- Values usually specified in decibels $[dB]$ by $20 log(x)$.
- When $\beta = 1$ it is called unity feedback.
- When $A = 1$ it is called unity gain.
- Closely linked with [[Control Systems]] due to OAs being a negative feedback system.
- [Non-inverting Op-Amp formula proof](https://electronics.stackexchange.com/a/343052) assumes infinite [open loop gain](https://en.wikipedia.org/wiki/Open-loop_gain).
- [[Phase Shift]] is proportional to increased frequency at the input.
	- Output signals of amplifiers exhibit a time delay when compared to the inputs, which causes a phase difference.
	- In op-amps a phase shift of $-180 \degree$ will cause oscillation due to the inverting input adding another $-180 \degree$. ([Source](https://en.wikipedia.org/wiki/Phase_margin))

- [Loop Gain and its Effect on Analog Control Systems](https://www.analog.com/en/resources/technical-articles/loop-gain-and-its-effect-on-analog-control-systems.html)
[(PDF) Op Amps For Everyone](assets/op_amps_everyone.pdf)

## Integrator and Active LP Filter Op-Amp Configurations
[Integrator](https://www.electronics-tutorials.ws/opamp/opamp_6.html) and the [Active LP Filter](https://www.electronics-tutorials.ws/filter/filter_5.html) are the exact same configurations. Maybe values can be different? Difference between them is that in the Integrator the input is a Square Wave whereas in the Active LP filter the input is a sinusoidal wave.

## Buffer
An Op-Amp as a buffer can either be a voltage buffer or a current buffer. In the case of the voltage buffer, it converts a voltage from a high output impedance circuit into an identical voltage with low impedance. In the case of the current buffer, it converts a current signal with low output impedance into an identical current with high output impedance. When these configurations have unity gain, they are called followers. ([Source](https://en.wikipedia.org/wiki/Buffer_amplifier#Voltage_buffer))
