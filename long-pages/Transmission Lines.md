# Transmission Lines
**Transmission line** is basically two wires that act as a component due to the interactions they have between each other. All traces on a PCB can be thought of as transmission lines because of the planes/pours between the layers. 

The two lines between them have,
	- Capacitance because they are two conductors separated by an insulating medium.
	- Inductance due to the current through the conductor creating a magnetic field.

The characteristic impedance ($Z_{0}$) is fixed due to the geometry of the two conductors.

Equation for parallel wires, $Z_{0} = \frac{276}{\sqrt{k}}\log{\frac{d}{r}}$,
    - Distance between conductor centres $d$.
    - Conductor radius $r$.
    - Relative permittivity of insulation between conductors $k$.

Equation of coaxial lines, $Z_{0} = \frac{138}{\sqrt{k}}\log{\frac{d_{1}}{d_{2}}}$,
    - Inside diameter of outer conductor $d_{1}$.
    - Outside diameter of inner conductor $d_{2}$.
    - Relative permittivity of insulation between conductors $k$.

Equation based on the inductive/capacitive effects, $Z_{0} = \sqrt{\frac{L}{C}}$.
    - Inductance per unit length (pu) $L$.
    - Capacitance per unit length (pu) $C$.
    - Impedance increases as spacing increases. Greater spacing between the lines (or plates), which means less capacitance. Less cancellation of the inductor's opposing magnetic fields, which means greater inductivity. Therefore, the impedance increases because there is less current draw for the given voltage.
    - Relative permittivity is also known as **dielectric constant**.

Velocity factor, $vf = \frac{v}{c} = \frac{1}{\sqrt{k}}$.
    - Values range between 0.66 and 0.80 for typical two-wire lines and coaxial cables.
([Source](https://www.allaboutcircuits.com/textbook/alternating-current/chpt-14/characteristic-impedance/))

See [[Transmission Line Effects]].