- If an AC wave does not revolve around zero then it is said it has a **DC offset** or **DC bias**
- It's necessary when the power system makes a sudden change or fault,
	- For example, in an inductive load the current will lag the voltage by 90 degrees, and if the fault occurs when the voltage is zero, the current will be momentarily offset to its max positive or minimum value.
	- This current offset will be less depending on the source impedance.
	- In a 3-phase system, the different systems will react to a fault differently.
	- [(PDF) What is DC Offset](..\assets\Valence_DC_Offset_Summary.pdf)

## Removing
- Removing the DC offset is usually done with [[Capacitors]]
- Basically ignores the offset and outputs the signal around 0V.
- Converts PWM to AC signals based on the duty cycle.
([Source](https://www.diystompboxes.com/smfforum/index.php?topic=100721.0))