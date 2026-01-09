# Ground Loops 
A **ground loop** happens when two electrical devices are connected to a common ground via different paths and they are also connected to each other, thus creating a loop.

A scenario is when a high current and a low current devices have the same return path, and the impedance of the ground wire with the high current flowing through it creates a voltage that affects the low current device output.
 
Ground loops can also become an issue where a device would have multiple grounds for redundancy.

Depending on the scenario it can have different effects.
- It can effect the voltage reference of an ADC.
- In the case of daisy-chained guitar pedals, the power return path affects the signal return path.

Fix would be to have high impedance and low impedance return paths. Same effect is true for having an analogue ground plane and a digital ground plane. In PCBs, can be fixed with stitching and isn't usually a big issue. Can also have the Grounds connect together to a common point instead of having one flow through the other.

Not to be confused with [[Current Loops]].

([Source](https://en.wikipedia.org/wiki/Ground_loop_(electricity)))
