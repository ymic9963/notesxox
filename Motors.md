# Motors
Motors uses electromagnetism to create motion, therefore they convert electrical energy into mechanical energy with permanent magnet and an electromagnet.

Definitions,
- **Stator** = magnets around the edge of the motor
- **Rotor** = thing that spins inside
- **Armature** = the winding

Generally more voltage = more power = more torque.

Common to use STEP/DIR or CW/CCW for operating stepper (and sometimes servo) motors. STEP is square pulses and tells the motor how much to move, DIR is the directionand is high/low. CW is clockwise movement, CCW is counter-clockwise movement and both are square pulse inputs.

[What is STEP/DIR and CW/CCW control?](https://docs.tenet-tech.co/motion-control-primer/what-is-stepdir-and-cwccw-control)

[Stepper Motor Maximum Speed and Power Calculator](https://www.daycounter.com/Calculators/Stepper-Motor-Calculator.phtml)

## Types
- (Brushed) DC Motor, original design
- Brushless DC Motor (BLDC - it is not DC)
- Shunt DC Motor
- Series DC Motor
- Servo Motor
- Vibrating Motor
- Stepper Motor
- Universal Motor

### (Brushed) DC Motor
Stator supplies a rotating magnetic field that drives the armature. There is a set of magnets in the stator, and a coil of wire in the centre with current going through it. Windings are connected to the commutator, which is a metal surface that the brushes can come to contact with. The brushes touch the commutator and complete the circuit. The commutator and the brushes replace the wire connection to the metal coil in the centre. The centre coils are turned off/on in sequence which causes torque. This motor only has two wires.

### Brushless DC Motor (BLDC)
This motor is NOT a DC component!

The rotor is the permanent magnet and the coils do not rotate. Due to no rotation, no commutator or brushes are required. Torque is achieved by sequentially changing which coil on the stator is on. Coils are spaced in degrees of separation, e.g. 3 coil motor has the coils spaced by 120 degrees. Coils can be configures in a variety of [windings](https://www.bavaria-direct.co.za/scheme/common/) but usually are wired in a delta configuration or a DLRK winding

BLDCs are usually controlled by an [[ESC]] which are 6 [[MOSFETs]](2 for each phase) and [[PWM]]. [[ESC]] can detect the back emf which is generated from the permanent magnets moving over non-energised coils. This can be used to detect the position and some BLDCs have a hall effect sensor which detects the position of the magnets and can therefore determine the position.

Field Oriented Control (FOC) is also a thing.

**Advantages**,
- BLDCs are much more efficient compared to brushed DC motors.
- Can be controlled with feedback mechanisms to deliver precise torque and speed. This in turn reduces wasting energy of unnecessary usage.
- Lower noise and higher durability.

### Shunt DC Motor
Variety of brushed motor that has field windings connected in parallel (shunt) with the armature, and they have a low current because of that. Used for applications that require a constant torque.

### Series DC Motor
Like the shunt motor, but the field windings are connected in series instead. Entire armature current passes to the winding, creating much faster speeds. They can't regulate the speed because the supply voltage can't be adjusted. They are good for applications that require high starting torque.

### Servo Motor
Usually contain a DC motor, a control circuit, and gears (?). They are used in applications where accuracy is required. Angle of rotation is limited to 180 degrees. Receive a PWM control signal that represents the output position. PWM level is usually either 5 V or 3.3 V.

[(Source)](https://en.wikipedia.org/wiki/Servo_(radio_control)#Connection)

### Vibration Motor
Also called an Eccentric Rotating Mass (ERM) vibration motor. Non-symmetric mass attached to the shaft.

### Stepper Motors
Multiple toothed electromagnets are around a central gear. The magnets are turned on or off to align the gear with the teeth at that electromagnet. Each rotation to the next sequential electromagnet is called a step.

Comes in two varieties,

Unipolar,
- Two sets of coils.
- Coils are centre tapped and therefore a lot of wires (5, 6, or 8 usually).
- Simpler electronics because they don't have to reverse the direction of current in the coils.
- Centre tap only energises half of each coil, so they have less torque than the bipolar variety.

Bipolar,
- Two sets of coils.
- Usually 4 or 8 wires.
- Steps are achieved by changing the direction of current within those coils.

To connect to a stepper usually you have the 4 pins (A1/A2 or AOUT1/AOUT2, and B1/B2 or BOUT1/BOUT2) from the driver, and then you have the 6-pin servo connector. Check the datasheet of the driver but usually the servo inputs are grouped by the letter, so A1/A2 would be one phase the B1/B2 would be the other. On a 6-pin servo, pins 2 and 5 are not connected.

### Universal Motor
Runs on both AC and DC. With AC there can be issues with noise.

([Wikipedia](https://en.wikipedia.org/wiki/Universal_motor))

## Sources
- [How To Motors](https://www.instructables.com/How-To-Motors/)
- [DC Motors Guide](https://uk.rs-online.com/web/content/discovery/ideas-and-advice/dc-motors-guide)
- [How does an Electric Motor work? (DC Motor)](https://youtu.be/CWulQ1ZSE3c?si=d-WEOai9bs3hDhPO)
- [What are Brushless DC Motors](https://www.renesas.com/us/en/support/engineer-school/brushless-dc-motor-01-overview)
- [Brushless Motor - How they work](https://www.youtube.com/watch?v=yiD5nCfmbV0)
- [How Brushless DC Motor Works?](https://howtomechatronics.com/how-it-works/how-brushless-motor-and-esc-work/)
- [Understanding ERM vibration motor characteristics](https://www.precisionmicrodrives.com/ab-004)
- [What's the Difference Between DC, Servo & Stepper Motors?](https://thepihut.com/blogs/raspberry-pi-tutorials/whats-the-difference-between-dc-servo-amp-stepper-motors)
- [(PDF) TI Precision Labs - Stepper Motor 1: Basics](assets/stepper_motor_1-basics.pdf)
