# Protection Diodes
![iRzgj.gif](../assets/iRzgj_1749650517796_0.gif) 
 Using diodes in this way on signal lines, clamps when the voltage on the Data Line is higher than $V_{cc}$ or when the Data Line is lower than $GND$.

 Clamping to $V_{cc}$ won't cause any issues because the capacitative loads will take care of the transients. They will provide a low impedance path for the spikes.

 These diodes can be [[Signal Diodes]] or [[Schottky Diodes]], and on [[USB]] lines it is common to find [[TVS Diodes]].

([Source](https://www.electronics-tutorials.ws/diode/diode_4.html))
[SE Question](https://electronics.stackexchange.com/questions/689760/signal-diode-to-protect-high-speed-data-lines)