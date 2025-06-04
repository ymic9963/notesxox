[[Zener Diodes]] can be used to regulate or stabilise a voltage source when the $R_{L}$ (and therefore $I_{L}$) varies. Connected in parallel to a load with an R in series to limit the current. Use $I_{ZT}$ to figure out what $R_{s}$ needs to be to create the voltage divisor.
![diode-diode24.webp](../assets/diode-diode24_1738851355682_0.webp)

A good circuit that shows how this could be implemented is in the CS5463 datasheet application example. Simulation is in [CS5463 Power Circuit Test](..\assets\CS5463 Power Circuit Test\). 

The example simulation above will not work for higher currents because the capacitor will lose its charge and therefore its voltage, then the zener will be at a lower voltage than required.