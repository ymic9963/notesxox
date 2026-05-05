# Amplifiers
Notes on amplifiers. They can be done by biasing [[BJTs]] or [[MOSFETs]] (or other).

## Classes
The class of an amplifier is an indication of its efficiency, as well as other characteristics.

### Class A
Uses one transistor biased so that it can output correctly the full input signal to the base. The output is the inverted input.

Due to the biasing, it means that the transistor is always on, even when no current is present at the base. This is the main problem with Class A amps. 

Q-Point is usually half of the supply.

![Electronic_Amplifier_Class_A.svg.png](assets/Electronic_Amplifier_Class_A.svg.png)

### Class B
Uses two transistors, an NPN and a PNP, where one amplifiers the positive waveform, and the other the negative waveform. Die to only amplifying half of the wave, it does not need to be as biased as high as a Class A.

An issue with this class is that it can cause zero-cross distortion.

Q-Point is usually at or close to cut-off (no current).

![Electronic_Amplifier_Push-pull.svg.png](assets/Electronic_Amplifier_Push-pull.svg.png)

### Class AB
Similar to Class B, but it is biased a little bit higher than what a Class B would be.

![Electronic_Amplifier_Class_AB_Bipolar.svg.png](assets/Electronic_Amplifier_Class_AB_Bipolar.svg.png)

### Class D
Work completely differently to the other three. They use PWM and other things. Kind looks like a SMPS.

All modern small speakers and audio interfaces are Class D.

[(Video) Audio amp classes as fast as possible!](https://www.youtube.com/watch?v=d8ug0NbaIds)
([Wikipedia](https://en.wikipedia.org/wiki/Power_amplifier_classes))

## Types
[[Operational Amplifiers]]
