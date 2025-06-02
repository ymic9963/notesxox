# Signal Ringing
- Brief oscillation that looks like a ripple on a pond when observed in an oscilloscope.
	- It is a response to sudden change in the input signal.
- The time it takes for the ripple to fall within the correct range is called the **settling time**.
- Sometimes referred to as a [[Voltage Ripple]], but that is more specifically used for power supplies or for DC with unwanted AC components.
- Can be less severe than what it measured on the oscilloscope.
	- This is due to the probe and the inductance it adds to the signal.
	- Can use a wire tip at the ground barrel to minimise the inductance.

## Potential Sources
- Source of ringing depends on if the trace is long or short,
    - See transmission line effects in [[Transmission Lines]].
- In short traces, ringing can be caused by [[Parasitic Components]].
    - A sudden change in the input causes these components to resonate at their characteristic frequency domain.
    - Faster switching frequency increases parasitic effects.
- In long traces, ringing is more likely caused by signal (frequency) **reflection** due to an impedance mismatch.
- Unwanted trace stubs causing reflections.
- [[Ground Loops]] can cause ringing due to the different potential between the grounds.
- Ringing can be seen from the energy remaining in parasitic inductances/capacitances forming [[LC Circuits]].
    - Seen mostly in [[DCDC Regulators]] or when [[MOSFETs]] are switching a load on/off.

## Fixes
- Adding dampening resistors near the signal source.
- [[Impedance Matching]] with [[Terminating Resistors]].
- Short traces with uniform width.
    - Place critical components close to power source.
    - Place components that work together close together to minimise loop areas.
- Don't split ground plances,
    - See [[Ground Loops]].
    - Place stitching vias to the ground plane.
- Incorporate low ESR decaps.
- In the case of [[DCDC Regulators]],
    - Can do [[Bootstrapping]].
    - Add a gate resistance with or without a diode path for different turn on/off times.
    - [[RC Snubber]]

## Issues
- Can cause increased [[EMI]], which in turn causes noise and interference.
    - This can radiate across the ground plane
- Increased current flow.
- Decreased performance due to the lag caused by the settling time.
- Increased component stress.
- Bit errors and data corruption.
- Timing errors.
- Signal overshoots and undershoots.

- [(PDF) Controlling switch-node ringing in synchronous buck converters](..\assets\slyt465.pdf)
- [What Causes Ringing On A PCB And How To Solve It](https://resources.altium.com/p/what-causes-ringing-on-a-pcb-and-how-to-solve-it)
- [How To Reduce Ringing In PCB Designs](https://www.protoexpress.com/blog/how-to-reduce-ringing-in-pcb-designs/)
- [(PDF) Parasitic Oscillation and Ringing of Power MOSFETs](\assets\application_note_en_20180726_AKX00066.pdf)