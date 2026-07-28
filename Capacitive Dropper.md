# Capacitive Dropper
Used drop the mains AC to a lower level without the use of a transformer.

This can be a very sketchy circuit. The power is non-isolated, and the output will reach the line voltage at o/c. Therefore, the circuit should have a fuse (or the resistor could be a fuseable resistor), capacitor should be a [[Safety Capacitor#Class-X Capacitors]] so that it can fail s/c, and a bleeder resistor should be placed across the capacitor. If there is a short at the load, the X capacitor will fail short to trigger the fuse. An inrush resistor is also used to prevent the initial current spike.

It works mainly with the capacitor's reactance $X_{C} = 1 / (2 \pi \times 60 \times 100e-9) = 26539 \Omega$, which means that $I_{out} = (170 / 26539 = 6 mA$.

[capacitive-dropper.asc](assets/capacitive-dropper.asc)

- [Wikipedia](https://en.wikipedia.org/wiki/Capacitive_power_supply)
- [DigiKey](https://www.digikey.co.uk/en/maker/projects/capacitive-dropper/965d2328b35e43079e4eb99cf717137f)
- [My Reddit post](https://www.reddit.com/r/AskElectronics/comments/1v1staa/what_placement_of_the_inrush_resistor_is_best_for/)
