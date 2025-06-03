# DCDC Regulators
- **DC-to-DC Regulators**, also called **Switch Mode Power Supplies** (**SMPS**), have replaced in most cases the traditional linear power supplies as a way to cut power consumption, reduce heat dissipation, size, and weight.
- Confused with Switching Regulators but a switching regulator is a part of the circuit and not the actual circuit.
- Used for high efficiency situations.
- Uses semiconductor switching to provide the required voltage.
- Consists of a power switching stage and a control circuit.
- Can provide be a **Buck** (step-down), **Boost** (step-up), or **Buck-Boost** (inverted, > or <V_{out}).
	- Unlike [[Linear Dropout Regulators]] which are only step down.
- Can run on **Current Continuous** ($I$ never 0) or **Discontinuous Mode** (equations below change in this mode).
- Can be **Synchronous**, with a MOSFET instead of a diode.
- A MOSFET is sometimes used in the place of the diode due to the reduced voltage drop and lower internal resistance
- Having multiple regulators at different phases reduces the power loss.
- Switching Controllers are sometimes used in the case of high currents, where the switching happens externally and is controlled by the IC.
- [[Bootstrapping]] might be necessary.
- Consider an [[RC Snubber]].
  
  [[Designing a DCDC Regulator]]
  [(PDF) Switching regulator fundamentals](..\assets\snva559c.pdf)
  [(PDF)  Efficiency and Power Characteristics of Switching Regulator Circuits - 1991](..\assets\an46.pdf)
  [(PDF) An Accurate Approach for Calculating the Efficiency of a Synchronous Buck Converter Using the MOSFET Plateau Voltage](..\assets\slvaeq9.pdf)
  [(PDF) Step Down DC/DC Converter Examination of Losses](..\assets\TWHB-01e.pdf)
  [(PDF) Switching Regulators for Poets](..\assets\an25fa.pdf)
  [(PDF) Linear and Switching Voltage Regulator Fundamental Part 2](..\assets\snva559.pdf)
  
### [[Buck]]
### [[Boost]]
### [[Buck-Boost]]
### [[Flyback]]
### [[Ćuk]]

### Sources
- [Electronics-Tutorials](https://www.electronics-tutorials.ws/power/switch-mode-power-supply.html)
- [(PDF) Switch Mode Power Supply Topologies (Part I)](..\assets\01114A.pdf)
- [Buck converter](https://en.wikipedia.org/wiki/Buck_converter)
- [The Engineers Guide to Voltage Regulators](https://www.keysight.com/used/gb/en/knowledge/guides/voltage-regulators)