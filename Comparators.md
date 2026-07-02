# Comparators
An inverting or non-inverting device that compares two inputs and outputs a logic signal depending on which is larger. Non-inverting is also called a [Schmitt Trigger](https://en.wikipedia.org/wiki/Schmitt_trigger).

Common for comparators to have **hysteresis**, meaning the output depends on both the current and past input. For comparators this means that to go from high to low or from low to high, different voltages are needed.

Used the TLV703 before.

The output $V_{o}$ is $1$ if $V_{+} > V_{-}$, and $0$ if $V_{+} < V_{-}$.

If usinga comparator to check if a voltage has been reached, the voltage needs to be scaled depending on the comparator's supply. For example, if 360V is the max, and 200V is the logic high, 190V is the logic low, and op-amp supply is 5V,
$$
V_{h} = 5 * 200 / 360
V_{l} = 5 * 190 / 360
$$

Be careful of input bias currents as the may affect reference voltages when using large resistor dividers,

[(XLSX) Schmitt Trigger Calculations Spreadsheet](assets/schmitt-trigger-calcs.xlsx)
[Hysteresis Comparator Calcular](https://www.allaboutcircuits.com/tools/hysteresis-comparator-calculator/)
