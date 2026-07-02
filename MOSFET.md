# MOSFET
**Metal Oxide Semiconductor Field Effect Transistor**. Usually has 3 pins which is Gate, Drain and Source. Comes in p-channel (pMOS) and n-channel (nMOS) variants. 

General pneumonic for functionality, **n**MOS needs **n**egative $V_{GS}$ to turn off, whereas **p**MOS needs **p**ositive $V_{GS}$ to turn off. (Compared to $V_{TH}$), or **n**MOS needs **p**ositive $V_{GS}$ to turn on, whereas **p**MOS needs **n**egative $V_{GS}$ to turn on. This means that the gate voltage needs to be either higher or lower than the voltage at the source.

The Gate is basically a capacitor, and therefore due to the dielectric, the current flowing through it is very small. There is an inrush of current to the gate for this reason as well.

A MOSFET has a **Linear Region** where the device is ohmic ($I_{DS}$ and $V_{DS}$ increase proportionally at the same rate, see glossary), and a **Saturation Region** where $I_{DS}$ only increases slightly with increased $V_{DS}$.

See [[Transistors#Comparison]] for comparisons with other transistors.

## SOA
The **Safe Operating Area** (**SOA**) in a MOSFET's datasheet shows the currents it can support depending on the  $V_{DS}$ and $I_{D}$ and different turn on times. It shows that turning a MOSFET on faster with the same drain-source voltage can make it withstand higher currents. 

To use these curves, it would be best if an oscilloscope is used to inspect the power signal (voltage and current using the appropriate probes) and then integrating to get the total energy of the curve (total energy is the area under a power curve).

Then to find the equivalent time of the signal rather than the actual time you would divide this energy by the max power. At the max power point, note down the  $V_{DS}$ and $I_{D}$ and then all the data required to understand whether the MOSFET is in the SOA is gathered. See [(PDF) Using MOSFET Safe Operating Area Curves in Your Design](assets/sluaao2.pdf)

## Capacitances
![QA_0506_Byers_MOSFET_equiv.jpg](assets/A_0506_Byers_MOSFET_equiv_1743609348227_0.jpg)

- Input capacitance is $C_{gs}$ or $C_{iss}$.
- Output capacitance is $C_{ds}$ or $C_{oss}$.
- Reverse transfer capacitance is $C_{dg}$ or $C_{rss}$.
- Also the Miller capacitance, see [[Miller Effect]].
- All of these capacitances depend on $V_{ds}$.

([Source](https://electronics.stackexchange.com/questions/83712/gate-capacitance-and-miller-capacitance-on-the-mosfet))

[(PDF) Understanding Power MOSFET Parameters](assets/an-1001_a1611.pdf)

## Common MOSFET Symbols

![mosfet-symbols.png](assets/mosfet-symbols.png)
Body and source are usually tied together in symbols.

### Enhancement Mode
- Normally Open/Off, does not conduct at $V_{GS} = 0$.
- nMOS: $V_{GS} > V_{TH}$, will turn it on.
- pMOS: $V_{GS} < V_{TH}$, will turn it on.
- Most common.

### Depletion Mode
- Normally Closed/On, conducts at $V_{GS} = 0$.
- nMOS: $-V_{GS}$ will turn it off.
- pMOS: $+V_{GS}$ will turn it off.

## Uses
Some uses for MOSFETs.

### CMOS
nMOS and pMOS are used together in a complimentary fashion to get [[CMOS]].

### Switching
An n-channel can typically carry more current than p-channel, so they are preferred when switching heavy loads. Therefore they are used in [[High or Low Side switching]] with nMOS being more common for low-side switching and pMOS more common for high-side switching.

Common to have a pull up/down ([[Pull-up and Pull-down Resistors]]) at the gate which can then be driven by another IC/MCU pin. In the case of using a GPIO, to make the interaction with the gate safer, add a series resistor. In the old days it would fry the GPIO if it didn't have a current limiting resistor. This gate resistor also prevents oscillations happening at the gate.

[(PDF) Parasitic Oscillation and Ringing of Power MOSFETs](assets/MOSFET_ringing_Toshiba_app_note.pdf) 

When using pull up, the gate has very high impedance and therefore its voltage is essentially the source voltage (Similar to an MCU, which also has a MOSFET at its GPIO). Another way of thinking about this is that the gate is a resistor in series with a capacitor. The capacitor charges up and therefore the voltage at the gate is the source voltage, and voltage across the resistor is zero.

Switching current: $I = \frac{Q_{g}}{t_{sw}}$ where $t_{sw}$ is the rise time or fall time required from the FET. $Q_{g}$ is usually the total charge but only $Q_{gd}$ and $Q_{gs}$ are required to turn the MOSFET on or off. See source and below.

[(PDF) Power MOSFET gate driver fundamentals](assets/AN90059.pdf)
[(PDF) PRACTICAL CONSIDERATIONS IN HIGH PERFORMANCE MOSFET, IGBT and MCT GATE DRIVE CIRCUITS](assets/slua105.pdf)
[(PDF) MOSFET Gate Drive Circuit](assets/application_note_en_20180726_AKX00068.pdf)

Gate-drive power: $P_{g} = I_{g} \times V_{gs} =  Q_{g} \times f \times V_{gs}$

Simulation here for using a gate driver with a MOSFET: [mosfet-gate-with-gate-driver.asc](assets/mosfet-gate-with-gate-driver.asc) 

Can use the capacitor charge/discharge equation for an approximation of how long it'll take to charge up the gate.

Important to also check the $R_{dson}$ compared to drain current, drain-source current, and gate voltage. This is to ensure it doesn't heat up.

### Ideal Diodes
Using a MOSFET as a diode can be better because of the very small voltage drop and therefore less power dissipation (unlike a diode). See [[Power System ORing]]. This means they can also be used for **Reverse Polarity Protection** where the body diode is used to turn the MOSFET on initially, and then it fully turns on. See the [(PDF) Basics of Ideal Diodes](assets/slvae57b.pdf).

For the p-channel case, the body diode turns on the MOSFET initially and which then causes a positive voltage at the source, and a smaller voltage at the gate - a negative $V_{GS}$ since gate is connected to the low side. If the supply is connected backwards, then the gate will have a high voltage, and the source will have the lower voltage - a positive $V_{GS}$ - thus the MOSFET stays off. Similar concept can be applied to an nMOS.

### Other Uses
- Used for ORing a PWM signal. PWM pins go into n-MOSFETs then both outputs go into a pMOS to be inverted again. Example below, second pullup here is not needed and all MOSFETs are NO.

![image.png](assets/image_1732032192913_0.png)

- Push-Pull or Totem-pole configurations (see below). 0V at gates makes $V_{out}$ high, 5V makes $V_{out}$ low. Open-drain is when the pMOS is not implemented and you only have the nMOS pulling the signal low.

![image.png](assets/image_1732901326402_0.png)

## Architecture
![MOSFET.png](assets/MOSFET_1743500273456_0.png)
An nMOS has a p-type body and a pMOS has an n-type body, therefore the naming is decided based on the doping of the terminals. The body and the source are usually tied together, as shown in the symbols, which means that PN junction (body diode) forms between the terminals. Between source and drain there's an oxide layer that acts as an insulator. Metal plate on top of that is the gate, which makes it electrically isolated from the rest of the structure. Applying a voltage between the gate-source means that an electric field is created between them, which controls the flow of current. Unlike BJTs, it's unipolar, meaning it either controls the flow of electrons or holes. ([Source](https://circuitdigest.com/article/understanding-the-difference-between-bjt-and-mosfet-and-how-to-select-the-right-one-for-your-designs))

## Body Diode 
When $V_{GS} = 0V$, a MOSFET can still conduct in reverse, because of the body diode. This means there is a reverse current path with the gate off. In datasheets there is the Reverse Recovery Charge, $Q_{rr}$, which is the amount of charge that accumulates in the body diode. Body diode is due to the MOSFET structure and the PN junctions forming between the source/body and drain. It conducts current during its OFF state from **source to drain on nMOS** and, **drain to source on pMOS**. This also means that it provides a current path for the inductive current to bypass the MOSFET in its off state.

## GaN MOSFETs
([Video Source](https://youtu.be/vgmqUhvQlww?si=yptOMM44Z20EyxDD))
Gallium Nitride MOSFETs are used in modern power electronics, for the benefits they have over standard Silicon MOSFETs. These include,
- Low gate charge, which means easier switching.
- No body diode, which means there's no reverse recovery.
- Lower Miller capacitance.

### Sources
- [MOSFETs](https://www.electronics-tutorials.ws/transistor/tran_6.html)
- [MOSFET as a Switch](https://www.electronics-tutorials.ws/transistor/tran_7.html)
- [Enhanced body diode behaviour improves Qrr and Vsd](https://efficiencywins.nexperia.com/efficient-products/enhanced-body-diode-behaviour-improves-qrr-and-vsd)
- [What is the MOSFET body diode?](https://www.powerelectronictips.com/remember-mosfet-body-diode-faq/)
- [(PDF) Achieve Bidirectional Control and Protection Through Back-to-Back Connected eFuse Devices](assets/slva948.pdf)
- [(PDF) Understanding Power MOSFET Parameters](assets/an-1001_a1611.pdf)
- [(PDF) Power MOSFET Body Diode Continuous Current Carrying Capability](assets/snvaa86.pdf)
- [(Video) This CHIP Changed the WORLD! MOSFET (ElectroBOOM101 - 012)](https://youtu.be/lyfx8CL7AkI)
- [(Video) Everything You Need to Know about MOSFETs](https://youtu.be/ElTTOsj3y-Q)
- [(PDF) Basics of Ideal Diodes](assets/slvae57b.pdf)
