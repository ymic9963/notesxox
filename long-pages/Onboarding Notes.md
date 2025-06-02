- Onboarding exercise was based on the low current [SparkFun Current Sensor BOB - ACS723](https://www.sparkfun.com/products/14544).
	- [Schematic](https://cdn.sparkfun.com/assets/2/3/c/8/7/ACS723_Low_Current_Sensor.pdf)

## Actual Schematic
The entire board can be simulated with this LTspice circuit.
![image.png](../assets/image_1723020347897_0.png)

Zoomed in Op-Amp circuit shown below; it is used to increase the gain for low currents,
![image.png](../assets/image_1719924004438_0.png)

Simulating this circuit with a current source from -5 A to 5 A gives the following graph,
![image.png](../assets/image_1723033315041_0.png)
Vo, VIout, and Vref are probed.

## Simplified Circuit
- To simplify simulations, the ACS723 will be substituted with a voltage source from $0.5 V$ to $4.5 V$ (shown in above simulation in blue). This also removes all components relating to the ACS723.
- Vref will be changed to a voltage source instead of a pot for the biased inverting configuration to make it easier to visualise.
- Gain will also be a single resistor to make it easier to understand. Pot will be skipped as only one side is added in series with $R1$.
  id:: 66b33651-3e48-432a-81f7-246abb8490b5
- A universal Op-Amp will also be used instead of the OPA2334.
- No real reason to remove the capacitors but are ignored in calculations.
- Gain for the pictures below is set to 1 ($R2 / R1$).

## Biased Inverting Configuration
![image.png](../assets/image_1723024877519_0.png)

### Analysis
The Op-Amp can be considered a biased inverting configuration or a differential configuration. Setting $V_{ref} = 0$, it can be observed inverting the input below,
![image.png](../assets/image_1723033410964_0.png)

The output $V_{o}$ is the difference between $V_{IOUT}$ and $V_{ref}$ subtracted from the value of $V_{ref}$, or in an equation $V_{o} = V_{ref} - (V_{IOUT} - V_{ref})$. Another way to explain it is that Vref is the virtual ground and is used as the reference for both voltages ($V_{o}$ or $V_{IOUT}$). A way to check that could be to set $V_{ref} = 1V$ and that would give $V_{o} = 1.5 V$ at $V_{IOUT} = 0.5V$ which is what is observed below,
![image.png](../assets/image_1723033948112_0.png)

Setting the gain $G$ to be 2 by setting $R1 = 11 k\Omega$ adjusts the difference between the inputs $V_{IOUT}$ and $V_{ref}$ which means the equation above also changes to, $V_{o} = V_{ref} - G(V_{IOUT} - V_{ref})$.
![image.png](../assets/image_1723033977322_0.png)
Generalising the equation for the op-amp inputs,  $V_{o} = V_{+} - G(V_{-} - V_{+})$.

## Differential Configuration
![image.png](../assets/image_1723024817919_0.png)

## Observations
- Circuit is used to detect low currents, which is the reason for the op-amp stage.
- Setting $V_{ref} = 2.5V$ and realistically starting from $I_{IN} = 0A$ makes the board start outputting voltages starting from $2V5$ to $0V$.
	- Unless looking at negative currents, there is no need to go below $V_{ref} = 2V5$,
- To get a detailed reading around a specific current value, $V_{ref}$ should be set to the value of the ACS723 at that current value, and the gain should be set to max.
	- Do this using $V_{out} = 2.5 + 0.4 \times I_{centre} = V_{ref}$.
	- e.g. to get high resolution readings at around $1A$, $V_{ref} = 2V9$.
- Using this $V_{ref}$ you can find the op-amp output $V_{o} = V_{ref} - ([I_{measured} - I_{centre}] \times 0.4 G)$, where $I_{measured}$ is the current at which the output is measured. It is subtracted by the desired current to calculate how much we deviate from the $V_{o}$ and $V_{Iout}$ line intersect.
	- Can replace $I_{measured} - I_{centre}$ with $I_{deviation}$, which is the deviation in Amps from the centre point $V_{ref}$ at $I_{centre}$.
	- This equation can be used to only use the required measured current instead of finding the deviation, $V_{o} = V_{out} - G(0.4I_{measured} - V_{out} + 2.5) = V_{ref} - G(0.4I_{measured} - V_{ref} + 2.5)$.
		- Found by substituting rearranging $V_{out}$ in terms of $I_{centre}$.
	- The reason this is useful is you can set the upper or lower limits by finding where the op-amp saturates, and then move $V_{ref}$ so that the output is better mapped to the desired value.
	- For example in the case of $I_{centre} = 2A$, $V_{out} = 3.3 V$,
	- Deviating by $0.1 A$, $V_{o} = 3.3 - (0.1 \times 22 \times 0.4) = 2.4 V$.
	- By setting $V_{o} = 5V$ or by trial and error, the deviation can be calculated. In this case it is $-0.193A$ from the original $I_{desired} = 2A$.
	- Getting the new centre value by adding it, $I_{new centre} = 2 + 0.193 = 2.193 A$.
	- Using this in the first equation, the new reference is $V_{ref} = 2.5 + 0.4 \times 2.193 = 3.3772V$, and the op-amp will start to desaturate at this new reference.
	- Finding the ratio $V_{out}/V_{in} = 5/3.3772 = 0.67544$, and setting the pot to that value gives a current sensor that reads accurately starting from $2 A$.
![image.png](../assets/image_1723161318855_0.png)

### Equations
- Determine upper ($I_{UL}$) and lower ($I_{LL}$) limit of the desired current range.
- Find the average of the two to find the current at the centre point $I_{CP}$.
- Use the current sensor output equation with the above values to calculate the new $V_{ref}$,
	- $V_{out} = 2.5 + 0.4 \times (\frac{I_{UL} + I_{LL}}{2}) = 2.5 + 0.4 \times I_{CP} = V_{ref}$

## Other Notes
- Initially I thought of this circuit as an Op-Amp in the integrator and differential configuration.
- The ACS723 Current sensor can be modelled like shown below,
![image.png](../assets/image_1723126538588_0.png)
