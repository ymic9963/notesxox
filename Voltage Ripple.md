- **Voltage ripple** refers to the AC component of the DC output.
	- For example,  a 14V output may have a 100mV (0.1V) peak to peak ripple.
	- This means the voltage fluctuates between 13.95V to 12.05V, often at the supply frequency (50Hz/60Hz) or a multiple of it.
- A voltage ripple will also have a corresponding current ripple.
	- These losses are in the form of heat and are essentially wasted power.
- Modern day [[DCDC Regulators]] can achieve very low [[Voltage Ripple]] values, using innovative topologies, control schemes or filtering options.

## Issues
- For battery charging applications, poor ripple voltage management can reduce the lifetime of the battery.
- It can even cause the battery to become unexpectedly warm due to the internal resistance of the battery and I3R losses.
([Source](https://www.componentsbureau.com/latest-news/industrial/what-is-voltage-ripple-and-why-is-it-important))