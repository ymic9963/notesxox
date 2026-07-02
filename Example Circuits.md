# Example Circuits
These are some notes on circuits I've found somewhere and I wrote down my notes for explaining them.

## Toothbrush Charger
Found it on reddit [here](https://www.reddit.com/r/AskElectronics/comments/1qfu1nq/replicating_braun_3757_toothbrush_charger_circuit/#lightbox). After spending way too much time at work analysing it, it seems to be a [Colpitts Oscillator](https://en.wikipedia.org/wiki/Colpitts_oscillator), which is typically connected to the output of a [Common Base Amplifier](https://www.electronics-tutorials.ws/amplifier/common-base-amplifier.html). I believe this is how you generally design Colpitts Oscillator ciruits, as shown in the [Analog Devices page](https://wiki.analog.com/university/courses/electronics/comms-lab-colpitts-osc). More info on certain aspects of the Culpitts Oscillator in this [ESE Question](https://electronics.stackexchange.com/questions/517675/how-does-the-colpitts-oscillator-reach-a-loop-gain-of-1/517814#517814) and [Electronics Tutorials](https://www.electronics-tutorials.ws/oscillator/colpitts.html).

[Simulation](assets/toothbrush-charger.asc)
![replicating-braun-3757-toothbrush-charger-circuit.jpg](assets/replicating-braun-3757-toothbrush-charger-circuit.jpg)

The toothbrush charger circuit also implements a [[Capacitive Dropper]], to drop the mains AC to a lower level without the use of a transformer. It also has a bleed resistor for the capacitor.

## Voltage Doubler

[voltage-doubler.asc](assets/voltage-doubler.asc)

([Wikipedia](https://en.wikipedia.org/wiki/Voltage_doubler))
