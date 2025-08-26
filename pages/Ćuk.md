- Type of Buck-Boost converter, has the same output behaviour.
- Low ripple current.
- Reduced [[EMI]].
- Main energy storage component is the capacitor.
- Can operate in **discontinuous voltage mode**, where the voltage across the capacitor drops to zero during the on/off cycle.
- **Advantage**: continuous currents at the input and output of the converter. **Disadvantage**: high current stress on the switch

![Cuk_converter.png](../assets/Cuk_converter_1720609158340_0.png)
![Cuk_operating2.svg.png](../assets/Cuk_operating2.svg_1720614868617_0.png)
- **Off-state (switch open):** L1 and C1 get charged up; $V_{L2} = V_{out}$; at an active duty cycle state L_{2} is discharging;
	- At $t = 0$ no current flows in $L_{2}$ so $I_{L2} = 0$.
- **On-state (switch closed):** C1 discharges;  L2 is charging and induces an emf in the reverse direction which means $V_{out} = V_{c} + V_{L2}$.