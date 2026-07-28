# AC to DC Converter
Most often used to refer to converting [[Mains Power]] to [[DC]].

If using mains, then a [[Mains Filter]] may need to be implemented in certain situations.

See [[Unregulated Power Supplies]].

## Linear
For a linear power supply, the standard design is,
- [[Transformer]] to step down the mains voltage.
- [[Rectifier]] to rectify the AC power.If the transformer is centre-tapped only two diodes are required, instead of a diode bridge.
- After the rectifying stage, possible active or passive [[Power Factor]] Correction might take place.
- This includes a [[Smoothing Capacitor]] (also called filter capacitor) to minimise voltage ripple at the output of the rectifier. 
- A voltage regulator which at this stage can be a [[DC to DC Converter]]. Common are the LM317 and the LM337.

[Build Electronic Circuits.com](https://www.build-electronic-circuits.com/linear-power-supply/)

Linear circuits 
## Switching
Usually involves a [[Rectifier]] (with possible [[Power Factor]] Correction) and [[Smoothing Capacitor]] first, which then goes to a [[Flyback Converter]]. See [[SMPS Example]].

- [SMPS.us](https://www.smps.us/power-supply.html)
- [Circuit Basics.com](https://www.circuitbasics.com/what-is-a-switch-mode-power-supply/)
- [Hackatronic.com](https://www.hackatronic.com/switch-mode-power-supply-circuit-smps-block-diagram-working/)
- [LCSC.com](https://www.lcsc.com/blog/switched-mode-power-supply/)

## Reading
- [Proximworld.org](https://proximworld.org/ac-to-dc-converter-guide/)
- [(PDF) Audio Power Amplifier Design Handbook - 5th edition - Douglas Self](assets/ourdev_554203.pdf), Chapter 9
- [(PDF) Small Signal Audio Design - Douglas Self](<assets/Small Signal Audio Design.pdf>), Chapter 20
