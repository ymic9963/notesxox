# Capacitors
Passive component which has [[Reactance]] to oppose the current flow. Consists of two or more pieces of conducting material separated by an insulating material (dielectric). Insulating material could be paper, mica, ceramic, plastic or liquid. Charging current flows until the voltage across the plates is equal to the applied voltage. However, the capacitor only cares about the voltage difference between the two plates, and that is what determines the stored charge amount. Therefore, this means that the two plates can be at different voltages and the difference between them is what determines the total stored charge. Strength of charging current is at max when cap plates are fully discharged, and it doesn't charge linearly. 

Voltage across the capacitor is at its max when the current going through it is zero, and vice versa. Voltage lags the current by 90 degrees (think of +$j$ and -$j$ on a Re/Im diagram).

**When driven by DC**, based on the reactance formula, at 0 Hz frequency the impedance of the capacitor is infinite, therefore no current flows through. In series, no DC passes through for this reason, therefore it is said that a capacitor removes the DC bias of a signal, and provides AC coupling. Can be thought how there's no exchange of +ve or -ve charge on either side of the plates. Acts like a temporary storage device.

**When driven by AC**, it Will only accumulate a limited amount of charge before the voltage changes polarity and it discharges. The higher the frequency, the less charge will accumulate and the smaller the current opposition. Continuous charging/discharging creates a current path due to the electric field forming on the plates. Used for [[Coupling]].

**In parallel**, all have their capacitances added due to each one adding more plate area to the circuit.

**In series**, all have the same current flowing through them, therefore each capacitor has the same charge on it regardless of capacitance.

The $\tan(\delta)$ rating is used to calculate the ESR of a capacitor, because it's dependent on frequency.

Generally, when selecting a capacitor, its voltage rating must be at least two or three times greater than the expected operating voltage. ([Source](https://resources.pcb.cadence.com/blog/2022-what-size-capacitor-should-i-use)). This is to ensure it can handle voltage spikes, and that it will have a sufficient lifetime since it won't be used at its max voltage. 

A good rule of thumb is to select the biggest value in the smallest size. ([Source](https://www.schoolphysics.co.uk/age16-19/Electricity%20and%20magnetism/Electrostatics/text/Capacitor_charge_and_discharge_mathematics/index.html))

Capacitors have a current ripple rating for how fast the current can leave and enter.

See [[Ideal Capacitor]] for a more complex capacitor model.

###### Sources
- [Electrical reactance](https://en.wikipedia.org/wiki/Electrical_reactance)
- [Capacitors 1](https://www.electronics-tutorials.ws/capacitor/cap_1.html)
- [Capacitors 8](https://www.electronics-tutorials.ws/capacitor/cap_8.html)
- [Coupling Capacitor](https://www.tycorun.com/blogs/news/coupling-capacitor)

## Equations
- Total capacitance in series is the sum of $\frac{1}{C_{T}} = \frac{1}{C_{1}} + \frac{1}{C_{2}} + ... + \frac{1}{C_{n}}$.
- Total capacitance in parallel is the sum of $C_{T} = C_{1} + C_{2} + ... + C_{n}$.
- Charge, $Q = C \times V$.
- Capacitance, $C = \epsilon \frac{A}{d}$, with $\epsilon_{0} = 8.854 \times 10^{-12}$$ and $\epsilon = \epsilon_{0} \times \epsilon_{r}$.
	- Multi-layer Capacitors,$C = \frac{\epsilon_{0} \epsilon_{r} (n - 1) A}{d}$.
- Current in a capacitor,$i = C \frac{dV}{dt}$.
- Capacitor charging formula, $V_{c} = V_{s} ( 1 - e^{-t/RC})$.
	- In terms of time, $t = -RC \ln{1 + \frac{V_{c}}{V_{s}}}$.
- Capacitor discharge formula, $V_{c} = V_{s} e^{-t/RC}$.
	- Can be rearranged to $I = \frac{V_{s}}{R}e^{-t/RC}$.
	- In terms of time, $t = RC \ln{\frac{V_{s}}{V_{c}}}$.
- Reactance, $X_{C} = \frac{1}{2\pi f C}$.

## Types
- Multi-Layer Ceramic Capacitors
	- Used to replace low capacitance tantalum and aluminium electrolytic capacitors.
	- Dielectric (K) Classes 1, 2, and 3,
		- Class 1: C0G (NP0)
			- Do not exhibit a piezoelectric effect.
			- [Source](https://product.tdk.com/system/files/contents/faq/capacitors-0031/singing_capacitors_piezoelectric_effect.pdf)
		- Class 2: X5R, X7R
		- Class 3 is only available as leaded components
		- [Electronics Notes](https://www.electronics-notes.com/articles/electronic_components/capacitors/ceramic-dielectric-types-c0g-x7r-z5u-y5v.php)
		- [All About Circuits](https://www.allaboutcircuits.com/technical-articles/x7r-x5r-c0g...-a-concise-guide-to-ceramic-capacitor-types/)
- Electrolytic Capacitors
	- Tantalum electrolytic capacitor
		- High capacitance per volume
		- Very expensive
	- Aluminium electrolytic capacitors
- [Comparison](https://en.wikipedia.org/wiki/Capacitor_types#Comparison_of_types)
- Polymer,
    - Can be drop-in replacement for Electrolytic Polymer,
        - Can be drop-in replacement for Electrolytic..

## Uses
[[Decoupling Capacitors]]
[[Bulk Capacitors]]
[[Coupling]]
    - This also removes the [[DC Offset]]
[[Capacitive Voltage Divider]]
[[RC Circuits]]
[[RLC Circuits]]
[[EMI]] Filtering Capacitors
[[X2Y Capacitors]]

Some uses from [this video](https://youtu.be/zg_Ejf_LyjI?si=KNW9hegWQanJLLqk),
- Protecting the supply voltage when switching an inductive load.
- Removing DC noise on an inductive load by placing a cap in parallel which allows high frequencies to pass through.
- Cap in parallel of switch for debouncing. 

## DC Bias Characteristics of MLCCs
It is called **DC bias derating** and it only applies to Class 2 capacitors. As the applied DC voltage increases, the capacitor's effective capacitance decreases. At the same capacitance and voltage rating, the smaller the size the bigger the decrease. Higher rated voltages doesn't improve its DC bias characteristic. This is a problem in power systems, where there's HV and this will cause the capacitance to fall short of the required value. It is necessary to confirm the MLCC's effective capacitance based on the DC bias characteristic.

- As applied voltage increases to 3V,
	- Effective capacitance of an 0603 decreases by 60%, which is 40% its original value.
	- Effective capacitance of an 1206 decreases by 20%, which is 80% its original value.
([Source](https://community.infineon.com/t5/Knowledge-Base-Articles/DC-Bias-characteristics-of-Multilayer-Ceramic-Capacitor-MLCC/ta-p/250035))

## Notes on The Myth of Three Capacitor Values
Values of 10 uF, 1 uF, and 0.1 uF were historically used.

When using THT (leaded caps), they have low Impedance at high frequency, choose a small cap value and small size. If we want the lowest impedance at low frequency as well as the lowest impedance at high frequency, a common practice has been to add two or three capacitors in parallel, where a large value capacitor provides the low impedance at low frequency and a small value capacitor provides the low impedance at high frequency. The parallel combination leverages the best of both configurations. This is **NOT** the case with MLCCs.

For MLCCs, the inductance can be brought down by having multiple vias in parallel. When three different value capacitors with the same ESL are combined in parallel, two parallel resonance peaks are generated between their self-resonant frequencies (read about **parallel resonance circuit**). Designing a Power Distribution Network (PDN), means to keep the impedance profile at the IC flat and low. Reduce the resonance peaks by adding more capacitance and reduce loop inductance, by having capacitors close to power source and pins. Make sure to sculpt impedance profile by using the appropriate capacitor values. MLCC decoupling capacitors should always be the second components placed on the board.
([Source](https://www.signalintegrityjournal.com/articles/1589-the-myth-of-three-capacitor-values))
[Another greate article about this](https://codeinsecurity.wordpress.com/2025/01/25/proper-decoupling-practices-and-why-you-should-leave-100nf-behind/)

###### Testing this using Signal Chain Explorer
- Used as many series LRC shunts as desired,
- Capacitor values got from the provided [PSpice simulation files by Wurth for their MLCC caps](https://www.we-online.com/en/components/products/pbs/capacitors/multilayer_ceramic_chip_capacitors/mlcc_general_purpose/articles).
- Rounded cap. specs used are below (0805),
  
| Cap. | ESL | ESR | C |
|--|--|--|--|
|C_1| 416 pH | 3 mOhms | 10 uF |
|C_2| 250 pH | 8 mOhms | 1 uF |
|C_3| 375 pH | 16 mOhms | 100 nF |

- Using 3 different capacitor values,
  ![image.png](assets/image_1726485240791_0.png)
- Using the same capacitor values,
  ![image.png](assets/image_1726485293341_0.png)
- Inputted the values in the LRC shunts, pressed solve, then "Bode Chart" on the right.
- 50 Ohms at $V_{S}$.

## Q Factor
- Quality factor **Q** which is the ratio of the capacitors reactance and resistance at a specific frequency.
	- Equation, $Q = \frac{X_{c}}{ESR}$.
- Measure of the capacitor's efficiency,
	- The higher the Q factor, the closer it approaches the behaviour of an ideal capacitor.
- Dissipation factor is its reciprocal.
([Source](https://en.wikipedia.org/wiki/Capacitor#Q_factor))

  
