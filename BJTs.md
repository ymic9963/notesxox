# BJTs
Three pins, Emitter, Base, Collector. Symbol shown below where the arrow indicates the direction of current. Therefore PNPs are usually biased on the emitter side whereas NPNs are biased on the collector side.

![what_is_bjt_eb8a61f2d0fb49ec24977011fddd7166d91ab112.webp](assets/what_is_bjt_eb8a61f2d0fb49ec24977011fddd7166d91ab112_1743497776483_0.webp)

Arrow points to direction of current flow. For instance in the PNP case, current will flow from the emitter, out of the base and out of the collector. For the NPN, current flows from the base to the emitter and from collector to emitter.

Pneumonic is PNP = **P**ointing I**N** and NPN = **N**ot **P**ointing I**N**.

See [[BJT vs MOSFET]] for differences of the two FET types.

A Darlington transistor (or Darlington pair) is two BJTs with the emitter of one being fed into the base of the other, thus providing much higher current gain.

Operate in three different regions ([Source](https://www.tutorialspoint.com/basic_electronics/basic_electronics_transistor_regions_operation.htm)),
- Active Region, usually means it acts as an amplifier, $I_{c} = \beta I_{b}$.
- Saturation, usually fully-on switch,$I_{c} = I_{in}$.
- Cut-off, usually fully-off switch, $I_{c} = 0$.

For the BJT to fully open, $V_{BE} = 0.7V$ approx. and $V_{CE}$ is given in the datasheet of the transistor, but is usually close to 0 when fully open.

## Equations
- Currents, $I_{E} = I_{B} + I_{C}$.
- Alpha, $\alpha = \frac{I_{C}}{I_{E}} = \frac{\beta}{\beta + 1}$.
- Beta, $\beta = \frac{I_{C}}{I_{B}} =  \frac{\alpha}{\alpha - 1}$.
	- Small signal AC beta $\beta_{AC}$, same as $\beta_{f}$, and same as $h_{fe}$.
	- Large signal DC beta $\beta_{DC}$, same as $\beta_{F}$, and same as $h_{FE}$.
	- Hybrid parameter $h$. Subscript 'f' subscript means forward gain and 'e' subscript means common emitter.
- Voltage gain $A_{v} = \frac{V_{out}}{V_{in}} = \frac{I_{C}R_{L}}{I_{E}R_{in}} = \alpha \frac{R_{L}}{R_in}$.
	- Only used in common base configuration.
- Base-Emitter voltage $V_{BE} > 0.7V$, like a forward biased diode.
- Voltage across transistor $V_{CE} = 0V$ when fully open.

## Configurations
  Configurations are dependent on which pin is common in the circuit.

  ![tran54.webp](assets/tran54_1743434111087_0.webp)

- Common base,
	- Voltage gain.
	- No current gain.
- Common emitter,
	- Both current and voltage gain.
- Common collector,
	- No voltage gain.
	- Current gain.
	  
Configuration characteristics table,

|Characteristic  |Common Base|Common Emitter|Common Collector|
|----------------|-----------|--------------|----------------|
|Input Impedance |Low        |Medium        |High            |
|Output Impedance|Very High  |High          |Low             |
|Phase Shift     |0          |180           |0               |
|Voltage Gain    |High       |Medium        |Low             |
|Current Gain    |Low        |Medium        |High            |
|Power Gain      |Low        |Very High     |Medium          |
	  
Use NPN BJTs on the low-side, and PNP BJTs on the high-side (usually). See [[High or Low Side switching]].

## Uses
- See [[Level Shifting]]
- [[Transistor Biasing]]

### As A Switch
Small current at the base causes a higher current to flow through the emitter. Can be used in the case where an n-channel MOSFET source can't be tied to ground, and due to a BJT being current controlled, it is much easily used in such cases. See LTC4359 nSHDN pin circuit, where there is a resistor between Vss and ground. To find the resistor value at the base where the BJT is fully open, $R_{B} = \frac{V_{in} - V_{BE}}{I_{B}}$.

To use as a switch, in the PNP case current needs to be taken out of the base, and in the NPN case current needs to be given to the base. Common to have a pull-up/down so that the FET has a default state. Also common to add a resistor to the base to limit the current.

Note that when using it with a load, you want the voltage drop across the BJT to be as low as possible, therefore the base current ($I_{b}$) needs to be high so that the voltage across the BJT ($V_{ce}$) is low for the desired load current or collector current ($I_{c}$) through the BJT. In other words it needs to be as fully open as possible.

 ([Source](https://www.electronics-tutorials.ws/transistor/tran_4.html))

## Architecture
  Bipolar in the name is because of using both holes and electrons to make it function. Two P-N junctions, EBJ and CBJ shown below.
  ![Bipolar-Junction-Transistor.jpg](assets/Bipolar-Junction-Transistor_1743499585337_0.jpg)

## Early effect
Variation in the width of the base of the BJT due to a variation in the applied base collector voltage. ([Source](https://en.wikipedia.org/wiki/Early_effect))

## Sources,
- [Circuit Digest](https://circuitdigest.com/article/understanding-the-difference-between-bjt-and-mosfet-and-how-to-select-the-right-one-for-your-designs)
- [Electronics Tutorials](https://www.electronics-tutorials.ws/transistor/tran_1.html)
- [BJT Beta](https://www.allaboutcircuits.com/technical-articles/all-about-bjt-beta-understanding-terminology/)
- [Formulas and Equations](https://www.electricaltechnology.org/2020/11/bipolar-junction-transistor-bjt-formulas-and-equations.html)
- [Switching a Solenoid Using Arduino's 5V Output?](https://arduino.stackexchange.com/questions/77600/switching-a-solenoid-using-arduinos-5v-output/77602#77602)
