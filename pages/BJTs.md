- Three pins,
	- Emitter
	- Base
	- Collector
- Symbol,
	- ![what_is_bjt_eb8a61f2d0fb49ec24977011fddd7166d91ab112.webp](../assets/what_is_bjt_eb8a61f2d0fb49ec24977011fddd7166d91ab112_1743497776483_0.webp){:height 203, :width 244}
	- Arrow indicates direction of current.
	- Equations below are for NPN BJTs.
- Operate in three different regions,
	- Active Region, $$I_{c} = \beta I_{b}$$.
	- Saturation, fully-on switch, $$I_{c} = I_{in}$$.
	- Cut-off, fully-off switch, $$I_{c} = 0$$.
- Configurations are dependent on which pin is common.
	- ![tran54.webp](../assets/tran54_1743434111087_0.webp){:height 99, :width 328}
	- Common base,
		- Voltage gain.
		- No current gain.
	- Common emitter,
		- Both current and voltage gain.
	- Common collector,
		- No voltage gain.
		- Current gain.
- Configuration characteristics,
	- | Characteristic | Common Base | Common Emitter | Common Collector |
	  | Input Impedance | Low | Medium | High |
	  | Output Impedance | Very High | High | Low |
	  | Phase Shift | 0 | 180 | 0 |
	  | Voltage Gain | High | Medium | Low |
	  | Current Gain | Low | Medium | High |
	  | Power Gain | Low | Very High | Medium |
- Equations,
	- Currents, $$I_{e} = I_{b} + I_{c}$$.
	- Alpha, $$\alpha = \frac{I_{c}}{I_{e}} = \frac{\beta}{\beta + 1}$$.
	- Beta, $$\beta = \frac{I_{c}}{I_{b}} =  \frac{\alpha}{\alpha - 1}$$.
		- Small signal AC beta $$\beta_{AC}$$, same as $$\beta_{f}$$, and same as $$h_{fe}$$.
		- Large signal DC beta $$\beta_{DC}$$, same as $$\beta_{F}$$, and same as $$h_{FE}$$.
		- Hybrid parameter $$h$$
			- 'f' subscript means forward gain and 'e' subscript means common emitter.
	- Voltage gain $$A_{v} = \frac{V_{out}}{V_{in}} = \frac{I_{C}R_{L}}{I_{E}R_{in}} = \alpha \frac{R_{L}}{R_in}$$.
		- Only used in common base configuration.
- Base-Emitter voltage V_{BE} > 0.7V, like a forward biased diode.
- Voltage across transistor V_{CE} is 0V when fully open.
- Use NPN BJTs on the low-side, and PNP BJTs on the high-side (usually).
	- See [[High or Low Side switching]].
- [[BJT vs MOSFET]]
- ## As a Switch
	- Small current at the base causes a higher current to flow through the emitter.
	- Can be used in the case where an n-channel MOSFET source can't be tied to ground, and due to a BJT being current controlled, it is much easily used in such cases. See LTC4359 nSHDN pin circuit, where there is a resistor between Vss and ground.
	- To find the resistor value at the base where the BJT is fully open, $$R_{B} = \frac{V_{in} - V_{BE}}{I_{B}}$$.
	- [Transistor as a Switch](https://www.electronics-tutorials.ws/transistor/tran_4.html)
- ## Architecture
	- ![Bipolar-Junction-Transistor.jpg](../assets/Bipolar-Junction-Transistor_1743499585337_0.jpg){:height 225, :width 477}
	- Bipolar in the name is because of using both holes and electrons to make it function.
	- Two P-N junctions, EBJ and CBJ.
	- [Source](https://circuitdigest.com/article/understanding-the-difference-between-bjt-and-mosfet-and-how-to-select-the-right-one-for-your-designs)
- [Bipolar Transistor](https://www.electronics-tutorials.ws/transistor/tran_1.html)
- [BJT Beta](https://www.allaboutcircuits.com/technical-articles/all-about-bjt-beta-understanding-terminology/)
- [Formulas and Equations](https://www.electricaltechnology.org/2020/11/bipolar-junction-transistor-bjt-formulas-and-equations.html)
- [Switching a Solenoid Using Arduino's 5V Output?](https://arduino.stackexchange.com/questions/77600/switching-a-solenoid-using-arduinos-5v-output/77602#77602)