# ESC
Electric Speed Control.

- Use [[PWM]] to drive Brushless [[Motors]].
- They are usually 6 n-channel Power [[MOSFETs]] (2 for each phase in a 3-phase circuit).
- Using PWM, the controller is connected to the Gate terminal of the transistors, and switches between them accordingly to create torque in a motor.

## H-bridge / half-bridge
- H-Bridge is 4 MOSFETs, and can control speed and direction by using the MOSFETs to change the polarity of the motor supply.
- Half Bridge is 2 MOSFETs, and can only control speed and braking by shorting the windings.
- Quite a few ESCs use half bridges or H-Bridges because the reverse polarity is important in some motor scenarios, but H-Bridges can't drive BLDCs because they don't have 3 inputs.

### Sources
- [Make your own ESC](https://www.youtube.com/watch?v=W9IHEqlGG1s)
- [Rohm](https://techweb.rohm.com/product/motor/brushed-motor/397/)
