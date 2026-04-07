# Thyristor
Switchable diode, consisting of three PN junctions (PNPN). It is unidirectional meaning only the positive side of the AC wave is allowed through. A [[TRIAC]] is two thyristors connected in anti-parallel. Thyristors are sometimes called a silicon-controlled rectifier or **SCR**. Terminals of the device are anode (A) and cathode (K)with a gate (G) terminal.

Important parameters are,
- $V_{DRM/RRM}$ :: Max peak voltage allowed across the device
- $I_{T}$ :: Max current through device; can be RMS or average
- $I_{GT}$ :: Gate trigger current
- $V_{GT}$ :: Gate trigger voltage
- $I_{H}$ :: Holding current. The minimum value of anode current required to maintain the Thyristor in the on-state
- $I_{L}$ :: Latching current. If the current through the device doesn not reach the latching current while it is in the on-state, it will not stay on once the gate trigger is removed.

A thyristor turns on at positive voltage between A and K with $I_{L}$, and off when there is no gate signal and there is no current flowing through it. Usually this means at the zero-cross of the AC wave. Using this feature means the thyristor allows for **AC phase control**. 

This device is also thought of two BJTs, an NPN and PNP with gate terminals connected together.

In a typical lamp circuit with an RC filter connected to a diode on the gate of the thyristor, allows controlling the power delivered to the lamp - which would from 0% to 50%.

[(PDF) Thyristor Applications Information](assets/THYAPPS.pdf)
[Thyristor Tutorial](https://www.electronics-tutorials.ws/power/thyristor.html)
[Thyristor Circuit](https://www.electronics-tutorials.ws/power/thyristor-circuit.html)
[Understanding Thyristor SCR Specifications & Parameters](https://www.electronics-notes.com/articles/electronic_components/scr/understanding-scr-thyristor-datasheet-specifications-parameters.php)
[(PDF) AN2703 Parameter list for SCRs, Triacs, AC Switches, and Diacs](assets/an2703-parameter-list-for-scrs-triacs-ac-switches-and-diacs-stmicroelectronics.pdf)
