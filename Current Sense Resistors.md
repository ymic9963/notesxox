# Current Sense Resistors
Also called shunt resistors.

Used to detect and convert current to a measured output voltage ($R = V/I$). They have low resistance value (in the mOhms) to minimise power losses and high powered. Often connected to Current Sense Amplifiers (CSA) to minimise the impact of noise. When the circuitry down the circuit is a different voltage from the current path, usually use an isolation amplifier. They are placed high side to only have the CSR voltage drop.

A larger resistor means it will have higher max voltage rating and therefore better resolution. However this voltage value will get subtracted from the source voltage. Higher resistance also means higher $I^{2}R$ losses which means less power going to the load and becoming heat.

Also look at 4T sensing [here](https://en.wikipedia.org/wiki/Four-terminal_sensing#Operating_principle).

Higher gain in CSAs or larger CSRs provide higher V per A.

([Source](https://www.ttelectronics.com/blog/current-sense-resistors/))

[(PDF) Introduction to Current Sense Amplifiers](assets/sboa534.pdf)

## With Current Sense Amplifiers
CSAs are specially designed for use with CSRs. Less prone to noise and real-time overcurrent protection. 

If on the high-side,
- Able to detect load short to ground.
- Current is monitored directly from source.
- High immunity to ground disturbance.
- Reduces board space over using discrete components.

If low-side,
- Difficult to detect load short to ground.

If in-line,
- True phase current readings.
- Best feedback.
- Can obstruct signals i.e. PWM.
- 
