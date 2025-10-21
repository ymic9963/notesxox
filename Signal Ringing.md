# Signal Ringing
Brief oscillation that looks like a ripple on a pond when observed in an oscilloscope. It is a response to sudden change in the input signal. The time it takes for the ripple to fall within the correct range is called the **settling time**. Sometimes falsely referred to as a [[Voltage Ripple]], but that is more specifically used for power supplies or for DC with unwanted AC components. 

Can be less severe than what it measured on the oscilloscope. This is due to the probe and the inductance it adds to the signal. Can use a wire tip at the ground barrel to minimise the inductance.

## Potential Sources
- See [[Transmission Line Effects]] to when a trace will display ringing, however it can happen in non-transmission line scenarios such as switching.
- For example, [[Ground Loops]] can also cause ringing due to the different potential between the grounds. 
- Ringing can be seen from the energy remaining in parasitic inductances/capacitances forming [[LC Circuits]], which is seen mostly in [[DCDC Regulators]] or when [[MOSFETs]] are switching a load on/off.

## Fixes
- See the fixes in [[Transmission Line Effects]]
- In the case of ringing in [[DCDC Regulators]],
    - Can do [[Bootstrapping]].
    - Add a gate resistance with or without a diode path for different turn on/off times.
    - [[RC Snubber]]

- [(PDF) Controlling switch-node ringing in synchronous buck converters](.\assets\slyt465.pdf)
- [What Causes Ringing On A PCB And How To Solve It](https://resources.altium.com/p/what-causes-ringing-on-a-pcb-and-how-to-solve-it)
- [How To Reduce Ringing In PCB Designs](https://www.protoexpress.com/blog/how-to-reduce-ringing-in-pcb-designs/)
- [(PDF) Parasitic Oscillation and Ringing of Power MOSFETs](.\assets\application_note_en_20180726_AKX00066.pdf)
