# Comparators
An inverting or non-inverting device that compares two inputs and outputs a logic signal depending on which is larger. Non-inverting is also called a [Schmitt Trigger](https://en.wikipedia.org/wiki/Schmitt_trigger).

Common for comparators to have **hysteresis**, meaning the output depends on both the current and past input. For comparators this means that to go from high to low or from low to high, different voltages are needed.

Used the TLV703 before.

The output $V_{O}$ is $1$ if $V_{+} > V_{-}$, and $0$ if $V_{+} < V_{-}$.

[(XLSX) Schmitt Trigger Calculations Spreadsheet](.\assets\schmitt-trigger-calcs.xlsx)
