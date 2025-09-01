# RC Snubber
Consists of a resistor and capacitor that are connected in series from the switch node to ground. Might be a beneficial implementation when major current path is switched, like in [[DCDC Regulators]]. It provides a short-term alternative current path around the current switching device so that the inductive element may be safely discharged and it dampens the parasitic inductances and capacitances during the switching transitions. Reduces the ringing voltage and frequency and also reduces the number of ringing cycles. All of this helps to reduce the EMI emitted by the system. [[Flyback Diodes]] are also technically snubbers. Can also be thought of how [[Decoupling Capacitors]] are used that provide a low impedance path for high frequency currents to GND, but in this case the resistor is also there to dissipate the power.

- [Wikipedia](https://en.wikipedia.org/wiki/Snubber)
- [(PDF) Controlling switch-node ringing in synchronous buck converters](..\assets\slyt465.pdf)
- [(PDF) Power Tips: Calculate an R-C Snubber in Seven Steps](..\assets\ssztbc7.pdf)
	- Steps to calculate the values for the snubber.
- [EE Times](https://www.eetimes.com/calculating-an-r-c-snubber/?_ga)