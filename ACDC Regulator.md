# ACDC Regulators
These are the type of regulators used to convert [[AC Power]] (usually mains) to DC power. They involve rectification, then a capacitor bank, to (usually) a [[Flyback]] converter.

Most of the information below is from this video, [(Video) Every Component of a Switch Mode Power Supply Explained](https://www.youtube.com/watch?v=3FyXqNcqvRM)

## Components
- Mains or AC input.
- Rectification, usually full-bridge.
- Large capacitor for smoothing, rated at at least Vmax.
- (Coupled) Inductor (looks like a [[Transformers]]).
- Switch, usually a MOSFET, to take energy out of the inductor by shorting it to ground.
- Diode for preventing current from flowing back into inductor.
- Output capacitors for smoothing the output.

### Additional Components
- Indicator LED
- Output filtering (capacitors and inductors)
- Bleed resistors in parallel with the capacitors. Used for discharging the caps when the device is off and also to limit the voltage outputted when there is a short on the load.
- Shunt resistors for current measurements.
- Input filtering to prevent noise from going back into mains. Uses a common mode choke to cancel out the noise on both Live and Neutral inputs, and capacitors to provide a low-impedance path to the high frequencies.
- Input protection. This includes
    - [[Fuse]]
    - NTC Thermistor (See [[Thermistor]],when cold it has a high resistance that limits the current)
    - [[MOV]] for the spikes
    - More discharge/bleed resistors in parallel with the input capacitors.
- [[Safety Capacitor]].
- [[RC Snubber]] at the high noise nodes.
- Capacitor across MOSFET to prevent spikes.
- Controlled through [[Optocoupler]]s
