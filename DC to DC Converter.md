# DC to DC Converter
Usually when someone mentions a DC to DC converter, they mean a switching topology, and not a linear one. However, both are technically DC to DC converters. There are two main types, linear and switching.

## Linear
- [[LDO]]
- [[Zener Diode#Voltage Regulation]]

## Switching
Switching regulators have replaced in most cases the traditional linear power supplies as a way to cut power consumption, reduce heat dissipation, size, and weight.

Can run on **Current Continuous** ($I$ never 0) or **Discontinuous Mode** and can be **Synchronous**, with a MOSFET instead of a diode, which is **Asynchronous**. A MOSFET is sometimes used in the place of the diode due to the reduced voltage drop and lower internal resistance.

Having multiple regulators at different phases reduces the power loss. Switching Controllers are sometimes used in the case of high currents, where the switching happens externally and is controlled by the IC.

[[Bootstrapping]] might be necessary and consider an [[RC Snubber]] at the switching node.

- [[Buck Converter]]
- [[Boost Converter]]
- [[Buck-Boost Converter]]
- [[Flyback Converter]]
- [[Ćuk Converter]]

## Sources
- [Electronics-Tutorials](https://www.electronics-tutorials.ws/power/switch-mode-power-supply.html)
- [(PDF) Switch Mode Power Supply Topologies (Part I)](assets/01114A.pdf)
- [Buck converter](https://en.wikipedia.org/wiki/Buck_converter)
- [The Engineers Guide to Voltage Regulators](https://www.keysight.com/used/gb/en/knowledge/guides/voltage-regulators)

## Resources
- [(PDF) Switching regulator fundamentals](assets/snva559c.pdf)
- [(PDF)  Efficiency and Power Characteristics of Switching Regulator Circuits - 1991](assets/an46.pdf)
- [(PDF) An Accurate Approach for Calculating the Efficiency of a Synchronous Buck Converter Using the MOSFET Plateau Voltage](assets/slvaeq9.pdf)
- [(PDF) Step Down DC/DC Converter Examination of Losses](assets/TWHB-01e.pdf)
- [(PDF) Switching Regulators for Poets](assets/an25fa.pdf)
- [(PDF) Linear and Switching Voltage Regulator Fundamental Part 2](assets/snva559.pdf)
- [(PDF) ADI SMPS Topologies, Tips and Tricks](<assets/ADI Power Supply Seminar Section 1.pdf>) <- step by step design process for a Buck
- [(PDF) ADI PCB Layout, Optimisation and Packaging](<assets/ADI Power Supply Seminar Section 3.pdf>)

