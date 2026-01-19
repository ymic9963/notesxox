# Buck DCDC
Step-down converter.
![power-switchmode3.gif](assets/power-switchmode3_1720530230693_0.gif)

Standard Buck convertor diagram.
![Buck_conventions.svg.png](assets/Buck_conventions.svg_1720542707119_0.png)

Buck convertor timing diagram.
![Buck_chronogram.png](assets/Buck_chronogram_1720542724765_0.png)
  
Inductor V and I diagram to help visualise behaviour.
 ![ind5.gif](assets/ind5_1720543244512_0.gif)
 
- On state,
	- Switch is on.
	- Inductor and capacitor charge.
	- Current supply is the source.
- Off state,
	- Switch is off.
	- Diode completes circuit.
	- Current supply is the inductor.

- Capacitor helps with the voltage spikes when changing states.

- $V_{out}$ is the average of the on/off states, $V_{out} = \frac{t_{on}}{t_{on}+t_{off}} \cdot V_{in} = D \cdot V_{in}$.
	- Think of it like trying to heat something up by trying to use a higher temperature in shorter time intervals.
	- Riding a bike by pedalling once and letting the inertia propel you forward before you pedal again.

Nice video I saw [(Video) How Buck Converters Really Work (and Why Vout = D·Vin)](https://youtu.be/vQtKPedhi84?si=EKtn739VoQq52log) 

