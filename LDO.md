# LDO
Linear Dropout Regulators. Always step-down converters and are used to regulate voltage. Usually use [[BJT]] internally. There is a variety called Transistor Series Voltage Regulator but I'm unsure how it works. 

Might need a reverse current protection diode.

### Equations,
- Power loss $P_{L} = P_{in} - P_{out} = V_{in}(I_{Q} + I_{load}) - V_{out}I_{load}$.
    - If $I_{Q}$ is negligible, $P_{L} = (V_{in} - V_{out}) I_{load}$.
    - Used to calculate temperature rise of LDO.
- Equation is basically the all power going into the regulator subtracted by the power coming out of the regulator and going to the load so you can find the power used up by the regulator.

## Variants
- Non adjustable, e.g. 78xx/79xx
- Adjustable, e.g. LM317/337

## Parts
- [LM1117](https://www.ti.com/lit/ds/symlink/lm1117.pdf), can get it in fixed values e.g. for 5V to 3V3.
- [LM340 and LM78xx](https://www.ti.com/lit/ds/symlink/lm7800.pdf).
- [TLV761](https://www.ti.com/lit/ds/symlink/tlv761.pdf), modern alternative to the 1117 technology.

[(PDF) Linear and Switching Voltage Regulator Fundamental Part 1](assets/snva558.pdf)
[(PDF) AN-1482 LDO Regulator Stability Using Ceramic Output Capacitors](assets/snva167a.pdf)
[(PDF) How to Select Reverse Current Protection Diodes for LDO Regulators](assets/how_to_choose_reverse_current_protection_diode_for_ldo_an-e.pdf)
