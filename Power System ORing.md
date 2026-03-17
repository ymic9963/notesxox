# Power System ORing
If having multiple [[Power Sources]] (e.g. a backup battery and a main battery) power systems ORing with Schottky diodes is implemented to switch between the two supplies. Using [[Schottky Diodes]] reduces the available supply voltage and dissipates a lot of power. 

Can instead be done with ICs called **ORing controllers** (e.g. LTC4355). Use [[MOSFETs]] instead which dissipate a lot less power and have less voltage drop. Because of the MOSFET body diode, some current will leak from one of the supplies when ORing with MOSFETs. This is okay when it's not important to have charge from one supply go into the system. Solution to this is to use back-to-back MOSFETs, as a bidirectional power switch. Some ORing ICs can control b2b MOSFETs for this purpose.

- [Fundamentals of power system ORing](https://www.eetimes.com/fundamentals-of-power-system-oring/)
- [Ideal diode/ORing Controllers](https://www.ti.com/power-management/power-switches/ideal-diodes-oring-controllers/overview.html)
- [(PDF) Ideal Diodes and Prioritizers](assets/ideal-diodes.pdf)
- [(PDF) ORing MOSFET Controller with Comparator Circuit](assets/sboa383.pdf)
- [(PDF) Basics of Ideal Diodes](assets/slvae57b.pdf)
