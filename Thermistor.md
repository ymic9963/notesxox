# Termistors
Notes on thermistors.

A thermistor is a semiconductor device sensitive to temperature. It is considered accurate ($\pm 0.05 \degree C$ to $\pm 1.5 \degree C$ accuracy) and cost-effective and is usually made out of metallic oxides, binders, and stabilisers, which are materials with known resistance.

Working temperature for most is from $0 \degree C$ to $100 \degree C$. Their accuracy does not significantly change with age. Class A offer greater accuracy than Class B.

[[RTDs vs. Thermistors]]

A widely used thermistor is the 103AT-2 by Semitec.

The B parameter or B value is given in the datasheets and is used to calculate the temperature detected by the thermistor.

## Types
- Negative Temperature Coefficients (NTC) :: resistance decreases as temperature increases.
- Positive Temperature Coefficients (PTC) :: resistance decreases as temperature decreases.

## Configurations
- Hermetically Sealed Flexible Thermistor (HSTH). Sealed within PFA (plastic polymer) jackets to protect the sensing element from moisture and corrosion. Used to measure the temperature of an array of liquids ranging from oils and industrial chemicals to foods.
- Bolt- or washer-mounted sensors. Can be installed into standard-sized threaded holes or openings. Their small thermal mass enables them to respond to temperature changes rapidly. They’re used in many applications including household appliances, water tanks, pipes, and equipment casings.
- Surface-mounted thermistors Come with adhesive exteriors that can easily be stuck in place on flat or curved surfaces. They can be removed and re-applied and have several commercial and industrial applications.

([Source](https://www.omega.com/en-us/resources/thermistor))

## Example Circuit
Using a 10k thermistor (e.g. 103AT-2), the typical setup would be shown below.

Usually the thermistor would be at the bottom at the voltage divisor because it would dissipate less power (current limited by resistor) and therefore heat up less when idle. A capacitor is a good idea so that a [[Filter Circuits#Low Pass Filter]] is formed. The value is found from the cutoff frequency equation $f_{c} = 1 / 2 \pi RC$ and assuming the temperature range gives a thermistor value of 1k to 10k. Temperature doesn't change very fast so a low frequency of 2Hz was selected.

![thermistor-circuit.png](assets/thermistor-circuit.png)

[ESE Question](https://electronics.stackexchange.com/questions/39531/is-this-an-rc-filter)

## Converting to Temperature
To convert the thermistor voltage read by an MCU to temperature you would use the [Steinhart–Hart equation](https://en.wikipedia.org/wiki/Thermistor#Steinhart%E2%80%93Hart_equation) but a simpler method is to use the [B parameter equation](https://en.wikipedia.org/wiki/Thermistor#B_or_%CE%B2_parameter_equation). Temperatures are in Kelvin. It also requires a conversion of the ADC reading to resistance in order to use this equation.

Converting to temperature, use this equation for the ADC, where R2 is the thermistor resistance. It must be rearranged to find R2, which is R in the B parameter equation.
$$
ADC value = R2 / (R1 + R2) \times (2^{B} - 1)
$$

[Adafruit Guide](https://learn.adafruit.com/thermistor/using-a-thermistor)

[(PDF) Using the NTC thermistor](assets/MT5F51103_EN.pdf)
