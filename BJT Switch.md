# BJT As a Switch
Small current at the base causes a higher current to flow through the emitter. Can be used in the case where an n-channel MOSFET source can't be tied to ground, and due to a BJT being current controlled, it is much easily used in such cases. See LTC4359 nSHDN pin circuit, where there is a resistor between Vss and ground. To find the resistor value at the base where the BJT is fully open, $R_{B} = \frac{V_{in} - V_{BE}}{I_{B}}$.

To use as a switch, in the PNP case current needs to be taken out of the base, and in the NPN case current needs to be given to the base. Common to have a pull-up/down so that the FET has a default state. Also common to add a resistor to the base to limit the current.

Note that when using it with a load, you want the voltage drop across the BJT to be as low as possible, therefore the base current ($I_{b}$) needs to be high so that the voltage across the BJT ($V_{ce}$) is low for the desired load current or collector current ($I_{c}$) through the BJT. In other words it needs to be as fully open as possible.

 ([Source](https://www.electronics-tutorials.ws/transistor/tran_4.html))
