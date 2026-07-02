# Zener Diode
Designed to have a reverse breakdown voltage $V_{z}$ determined during manufacture. Used forward biased it behaves like a regular diode but used reverse biased the breakdown voltage is used, which is the most common usecase.

Must make sure $I_{z}$ is between the maximum or minimum ratings so that it continues to regulate its voltage. $Z_{ZT}$ and $I_{ZT}$ is the Zener impedance at that testing current. $Z_{ZK}$ and $I_{ZK}$ is the Zener impedance at that knee current, which is the minimum current because it's at the 'knee' point on the graph.

A power rating for a Zener is only under specific conditions. Its actual power rating in the case of high voltage transients is much higher. In some datasheets this specification is called "non-repetitive peak reverse power dissipation" ([example datasheet](https://assets.nexperia.com/documents/data-sheet/BZT52H_SER.pdf), see $P_{ZSM}$ and Figure 1).

![diode-diode11.gif](assets/diode-diode11_1720528965435_0.gif)

[Electronics-Tutorials](https://www.electronics-tutorials.ws/diode/diode_7.html)

## Uses
- [[Relays]]
- Voltage Regulation
- Clipping signals

### Voltage Regulation
Zener diodes can be used to regulate or stabilise a voltage source when the $R_{L}$ (and therefore $I_{L}$) varies. Connected in parallel to a load with an R in series to limit the current. Use $I_{ZT}$ to figure out what $R_{s}$ needs to be to create the voltage divisor. Remember their power limit!

![diode-diode24.webp](assets/diode-diode24_1738851355682_0.webp)

A good circuit that shows how this could be implemented is in the CS5463 datasheet application example. Simulation is in [CS5463 Power Circuit Test](<assets/CS5463 Power Circuit Test>). 

The example simulation above will not work for higher currents because the capacitor will lose its charge and therefore its voltage, then the zener will be at a lower voltage than required.

[(PDF) Using the TL431 for Undervoltage and Overvoltage](assets/slva987a.pdf)

### Clipping signals
To clip a signal,
![in-what-types-of-circuits-are-zener-diodes-used_en_01.png](assets/in-what-types-of-circuits-are-zener-diodes-used_en_01_1720528950994_0.png)

