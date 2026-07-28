# Thermal Management
Required to find if a component will overheat in the worst conditions. Usually done for [[Linear Regulators]] or [[DCDC Regulator]] , but can be done for other ICs. The temperature depends on the Power Dissipated ($P_{D}$), or Power Loss ($P_{L}$) of a component.

Find the **Power Dissipated** of the component, and multiply by the temperature resistance. To find the temperature at the junction or $T_{J}$, we assume the ambient temperature to be $T_{A} = 25 C\degree$ and we find the temperature change using $\Delta T = P_{dis} \times \theta _{JA}$. Finally the two values are added together to find the final temperature, $T_{J} = T_{A} + \Delta T$.

A heat sink can also be used which can be the polygon on the PCB layout. It can also be an external heat sink, which its thermal resistance can then be used in the calculation by just adding them together.

Some think of thermal management like a circuit, with the internals of the device being at the high potential, and the externals being at the low potential. The Power Dissipated is a current source. See the video below for examples.

## Generic Calculation Steps
- Use $V_{IN}$ & $V_{OUT}$.
- Find $I_{OUT}$ by adding however many components are on the output rail.
- If using a [[DC to DC Converter]] find the supply current, $I_{S} = \frac{V_{O} \cdot I_{O}}{V_{I} \cdot \eta_{SW}}$, with $\eta_{SW}$ being the switching efficiency.
- For [[LDO]] , supply current is the output current, $I_{S} = I_{O}$.
- Find $I_{Q}$, quiescent current.
- Find the power supplied to the regulator, $P_{REG} = V_{I}(I_{S}  +  I_{Q})$.
- Find $P_{loss} = P_{REG}  -  (V_{O}I_{O}) = V_{I}(I_{S}  +  I_{Q})  -  (V_{O}I_{O})$.
- Temperature Change, $\Delta T = P_{loss} \times \theta _{JA}$.
- Find $R_{\theta JA}$, make sure to choose based on heat sink area. Try different values for different copper areas and choose the best one.

## Resources
- [(PDF) Accurate Thermal Calculations on the Back of a Napkin](assets/slpa015.pdf)
    - "The back of the napkin thermal rule is simple to remember: 1 watt dissipated in 1 square inch of 2-oz copper causes a 100⁰C temperature rise."
    - 1 sq. inch = 6.45 cm
    - [(PDF) Wurth Electronics - Thermal Management 101](assets/Thermal_Management.pdf)
- [(PDF) Thermal Design θJA and ΨJT](assets/theta_ja_and_psi_jt_an-e.pdf)
    - Argues that $\theta _{JA}$ shouldn't be used and that the $\Psi_{JT}$ thermal characteristic parameter should be used instead.
- [(PDF) How to Properly Evaluate Junction Temperature with Thermal Metrics](assets/slua844b.pdf)
    - Talks about how $\theta _{JA}$ is heavily dependent on the PCB characteristics, whereas with $\Psi_{JT}$ it uses a much more complex thermal model.
    - $\theta _{JA}$ was used back in the day with components in cans which were not as in contact with the PCB as modern SMDs.
- [(PDF) Semiconductor and IC Package Thermal Metrics](assets/spra953d.pdf)
    - Talks about $\Psi$.
- [(Video) Thermal Considerations: Examples](https://youtu.be/oLpnYRStlpA?si=MfKdoNBUkBTYGpr8) 
- [(PDF) AN-2020 Thermal Design By Insight, Not Hindsight](assets/snva419c.pdf)
