# Linear Dropout Regulators
- aka the **LDO**.
- Always step-down converters.
- Used to regulate voltage.
- Usually use [[BJTs]] internally.
	- There is a variety called Transistor Series Voltage Regulator but I'm unsure how it works.
- [[Zener Diodes]] can be used to create a shunt voltage regulator, where they are in parallel with the load.
	- Common to use the [TL431](https://en.wikipedia.org/wiki/TL431) which replaces the Zener diode in a discrete scenario.
	- Can also be used in [Undervoltage and Overvoltage Detection](https://www.ti.com/lit/an/slva987a/slva987a.pdf)
	- Using Zener diodes like this is limited to around 100 mA.

### Equations,
- Power loss $P_{L} = P_{in} - P_{out} = V_{in}(I_{Q} + I_{load}) - V_{out}I_{load}$.
    - If $I_{Q}$ is negligible, $P_{L} = (V_{in} - V_{out}) I_{load}$.
    - Used to calculate temperature rise of LDO.
- Equation is basically the all power going into the regulator subtracted by the power coming out of the regulator and going to the load so you can find the power used up by the regulator.

## Variants
- Non adjustable,
    - e.g. 78xx/79xx
- Adjustable,
    - e.g. LM317/337

## Parts
- [LM1117](https://www.ti.com/lit/ds/symlink/lm1117.pdf)
    - Can get it in fixed values e.g. for 5V to 3V3.
- [LM340 and LM78xx](https://www.ti.com/lit/ds/symlink/lm7800.pdf).
- [TLV761](https://www.ti.com/lit/ds/symlink/tlv761.pdf)
    - Modern alternative to the 1117 technology.
- [TL431](https://www.ti.com/lit/ds/symlink/tl431.pdf)
    - Zener diode

[(PDF) Linear and Switching Voltage Regulator Fundamental Part 1](..\assets\snva558.pdf)