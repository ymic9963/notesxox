# Capacitors
Passive component which has [[Reactance]] to oppose the current flow. Consists of two or more pieces of conducting material separated by an insulating material (dielectric). Insulating material could be paper, mica, ceramic, plastic or liquid. Charging current flows until the voltage across the plates is equal to the applied voltage. However, the capacitor only cares about the voltage difference between the two plates, and that is what determines the stored charge amount. Therefore, this means that the two plates can be at different voltages and the difference between them is what determines the total stored charge. Strength of charging current is at max when cap plates are fully discharged, and it doesn't charge linearly. 

Voltage across the capacitor is at its max when the current going through it is zero, and vice versa. Voltage lags the current by 90 degrees (think of +$j$ and -$j$ on a Re/Im diagram).

**When driven by DC**, based on the reactance formula, at 0 Hz frequency the impedance of the capacitor is infinite, therefore no current flows through. In series, no DC passes through for this reason, therefore it is said that a capacitor removes the DC bias of a signal, and provides AC coupling. Can be thought how there's no exchange of +ve or -ve charge on either side of the plates. Acts like a temporary storage device.

**When driven by AC**, it Will only accumulate a limited amount of charge before the voltage changes polarity and it discharges. The higher the frequency, the less charge will accumulate and the smaller the current opposition. Continuous charging/discharging creates a current path due to the electric field forming on the plates.

**In parallel**, all have their capacitances added due to each one adding more plate area to the circuit.

**In series**, all have the same current flowing through them, therefore each capacitor has the same charge on it regardless of capacitance.

The $\tan(\delta)$ rating is used to calculate the ESR of a capacitor, because it's dependent on frequency.

Generally, when selecting a capacitor, its voltage rating must be at least two or three times greater than the expected operating voltage. ([Source](https://resources.pcb.cadence.com/blog/2022-what-size-capacitor-should-i-use)). This is to ensure it can handle voltage spikes, and that it will have a sufficient lifetime since it won't be used at its max voltage. 

Capacitors have a current ripple rating for how fast the current can leave and enter.

See [[Ideal Capacitor]] for a more complex capacitor model.

When using high voltage capacitors, it is good to adhere to some standards for how fast they should discharge. Ensure you add a bleeder resistor. ([Source](https://specap.com/resources/blog/high-voltage-capacitor-safety-design-guide)) - equation given here

Sources:
- [Electrical reactance](https://en.wikipedia.org/wiki/Electrical_reactance)
- [Capacitors 1](https://www.electronics-tutorials.ws/capacitor/cap_1.html)
- [Capacitors 8](https://www.electronics-tutorials.ws/capacitor/cap_8.html)
- [Coupling Capacitor](https://www.tycorun.com/blogs/news/coupling-capacitor)
- [SchoolPhysics](https://www.schoolphysics.co.uk/age16-19/Electricity%20and%20magnetism/Electrostatics/text/Capacitor_charge_and_discharge_mathematics/index.html)
## Equations
- Total capacitance in series is the sum of $\frac{1}{C_{T}} = \frac{1}{C_{1}} + \frac{1}{C_{2}} + ... + \frac{1}{C_{n}}$.
- Total capacitance in parallel is the sum of $C_{T} = C_{1} + C_{2} + ... + C_{n}$.
- Charge, $Q = C \times V$.
- Capacitance, $C = \epsilon \frac{A}{d}$, with $\epsilon_{0} = 8.854 \times 10^{-12}$ and $\epsilon = \epsilon_{0} \times \epsilon_{r}$.
	- Multi-layer Capacitors,$C = \frac{\epsilon_{0} \epsilon_{r} (n - 1) A}{d}$.
- Current in a capacitor,$i = C \frac{dV}{dt}$.
- Capacitor charging formula, $V_{c} = V_{s} ( 1 - e^{-t/RC})$.
	- In terms of time, $t = -RC \ln{1 - \frac{V_{c}}{V_{s}}}$.
- Capacitor discharge formula, $V_{c} = V_{s} e^{-t/RC}$.
	- Can be rearranged to $I = \frac{V_{s}}{R}e^{-t/RC}$.
	- In terms of time, $t = RC \ln{\frac{V_{s}}{V_{c}}}$.
- Reactance, $X_{C} = \frac{1}{2\pi f C}$.

## Types
- Multi-Layer Ceramic Capacitors
	- Used to replace low capacitance tantalum and aluminium electrolytic capacitors.
	- Dielectric (K) Classes 1, 2, and 3,
        - Class 1: C0G (NP0). Capacitors of this class do not exhibit a piezoelectric effect. [(Source)](https://product.tdk.com/system/files/contents/faq/capacitors-0031/singing_capacitors_piezoelectric_effect.pdf)
        - Class 2: X5R, X7R
        - Class 3 is only available as leaded components
        - [Electronics Notes](https://www.electronics-notes.com/articles/electronic_components/capacitors/ceramic-dielectric-types-c0g-x7r-z5u-y5v.php)
        - [All About Circuits](https://www.allaboutcircuits.com/technical-articles/x7r-x5r-c0g...-a-concise-guide-to-ceramic-capacitor-types/)
    - Very low ESR therefore ripple current for them is usually not an issue.
- Electrolytic Capacitors
	- Tantalum electrolytic capacitor. High capacitance per volume but very expensive
	- Aluminium electrolytic capacitors
	- Not negligible ESR so ripple current may sometimes need to be considered.
- Polymer Capacitors,
    - Can be drop-in replacement for Electrolytic.
- Film Capacitors
    - Good for when needing small values but want to avoid DC derating
        

[Comparison](https://en.wikipedia.org/wiki/Capacitor_types#Comparison_of_types)

## Uses
- [[Decoupling Capacitor]]
- [[Bulk Capacitor]]
- [[Coupling Capacitor]]
- [[Capacitive Voltage Divider]]
- [[RC Circuit]]
- [[RLC Circuit]]
- [[EMI]] Filtering Capacitors
- [[X2Y Capacitor]]
- [[Capacitive Dropper]]
- [[Feedforward Capacitor]]
- [[Smoothing Capacitor]]

Some uses from [this video](https://youtu.be/zg_Ejf_LyjI?si=KNW9hegWQanJLLqk),
- Protecting the supply voltage when switching an inductive load.
- Removing DC noise on an inductive load by placing a cap in parallel which allows high frequencies to pass through.
- In parallel of switch for debouncing. 

## DC Bias Characteristics of MLCCs
It is called **DC bias derating** and it only applies to Class 2 capacitors. As the applied DC voltage increases, the capacitor's effective capacitance decreases. At the same capacitance and voltage rating, the smaller the size the bigger the decrease. Higher rated voltages doesn't improve its DC bias characteristic. This is a problem in power systems, where there's HV and this will cause the capacitance to fall short of the required value. It is necessary to confirm the MLCC's effective capacitance based on the DC bias characteristic.

As applied voltage increases to 3V,
- Effective capacitance of an 0603 decreases by 60%, which is 40% its original value.
- Effective capacitance of an 1206 decreases by 20%, which is 80% its original value.
([Source](https://community.infineon.com/t5/Knowledge-Base-Articles/DC-Bias-characteristics-of-Multilayer-Ceramic-Capacitor-MLCC/ta-p/250035))

[(Video) Hidden Capacitance Killers, The Ones That Ruin Projects](https://www.youtube.com/watch?v=D80iWC3FGeA)

Video above shows an equation which is,

$Derating = \frac{Capacitance \times Rated Voltage}{Volume}$

The equation suggests to increase the packages size, which increases the dielectric volume, to limit derating.

## Q Factor
Quality factor **Q** which is the ratio of the capacitors reactance and resistance at a specific frequency.

Equation, $Q = \frac{X_{c}}{ESR}$.

Can be used to measure of the capacitor's efficiency. The higher the Q factor, the closer it approaches the behaviour of an ideal capacitor. Dissipation factor is its reciprocal.

([Source](https://en.wikipedia.org/wiki/Capacitor#Q_factor))

