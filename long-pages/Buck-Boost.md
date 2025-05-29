# Buck-Boost DCDC
Produces an inverted output voltage which can be greater or less than the input voltage, depending on the duty cycle. Typical schematic below,
![power-switchmode8.gif](../assets/power-switchmode8_1720602301458_0.gif)

Standard Buck-Boost converter symbol diagram,
![Buckboost_conventions.svg.png](../assets/Buckboost_conventions.svg_1720605196049_0.png)

Buck-Boost converter timing diagram
![Buckboost_chronogram.svg.png](../assets/Buckboost_chronogram.svg_1720605232053_0.png)
 
- On state,
    - Voltage from the source is the same across the inductor and it charges.
- Off state,
    - Inductor becomes the supply outputting towards the bottom.

- Voltage is across the load is equal to the inductor voltage
	- Equation: $V_{out} = \frac{D}{1 - D} \cdot V_{in}$
	- **Note:** for a 5/12 V conversion $D_{5/12V} \approx 0.4167$ and for $D_{12/5V} \approx 0.7058$ which is also $D_{12/5V} = 1 - D_{5/12V}$.
