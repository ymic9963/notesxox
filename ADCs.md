# ADCs
Analogue to Digital Converter notes.

Five main architectures are listed below.

Sampling rate of an analogue signal must be at least double the original signal frequency, so as to avoid aliasing (Nyquist). Aliasing can also be avoided with filtering.

Bit resolution of an ADC is important.

Also see [[Sensor Bandwidth]].

([Source](https://dewesoft.com/blog/types-of-adc-converters))

## Value
The value of an ADC is the ratio of the input voltae to the reference, multiplied by the max ADC value (bit resolution - 1).
$$
ADC value = (2^{B} - 1) \times V_{in} / V_{ref}
$$
If using a voltage divisor at the ADC (very common) the equation becomes,
$$
ADC value = R2 / (R1 + R2) \times V_{cc} \times (2^{B} - 1) / V_{ref}
          = R2 / (R1 + R2) \times (2^{B} - 1)
$$
Process taken from [Adafruit](https://learn.adafruit.com/thermistor/using-a-thermistor)

## Architectures
- Successive Approximation (SAR)
- Delta-sigma ($\Delta \Sigma$)
- Dual slope
- Pipelined
- Flash

## SAR
- Simple circuit.
- High sample rates possible
- No anti-aliasing protection, must be implemented by designer.
- Max res.: 18 bits
- Max Hz: 10 MHz
- Used mainly in data acquisition systems.

## Delta-sigma ($\Delta \Sigma$)
- Use DSP.
- Commonly found it audio tech. and other high-end applications.
- Has multi-stage anti-aliasing due to over-sampling.
- Don't handle unnatural signals very well.
- Typically not as fast as SARs.
- Max res.: 32 bits
- Max Hz: 1 MHz

## Dual Slope
- Voltage input is allowed to run-up for a period of time, then a known voltage of opposite polarity is applied and allowed to run-down to zero. Comparing the run-up time, with the known voltage's run-down time, gives the input voltage value.
- Very precise and accurate.
- Slow.
- Cheaper than other architectures.
- Usually used in multimeters.
- Max res.: 20 bits
- Max Hz: 100 Hz

## Flash ADCs
- Uses comparators to compare the input with known reference values. A 10-bit flash ADC would therefore need 1024 reference values.
- Fastest, no latency.
- Circuit gets bigger and more power consuming with each bit.
- Max res.: 12 bits
- Max Hz: 10 GHz
- Commonly used in oscilloscopes.

## Pipelined
- Used in applications that need higher sample rates than SAR/Delta-sigma ADCs, but don't require ultra-high speed of flash ADCs.
- Same  concept as flash ADCs, but the comparisons happen in sequence and not at the same time.
- High sample rates are limited by the bit resolution due to the sequential/pipelined nature of the architecture.
- Very fast.
- Max res.: 16 bits
- Max Hz: 1 GHz

## Current Resolution
When using a [[Current Sense Resistors]] with an ADC, the max current through the resistor will give a specific max voltage across it. Therefore the resolution of the current measurement depends on the voltage across the resistor. 

Resolution is $Res = I_{max} / D_{max}$ in Amps. 150A mapped to the full range of a 16bit ADC, $Res = 150 / 2^{16}$. If using lower resistor values the whole ADC input range is not used. Considering $V_{sense, max} = I_{max} R_{sense}$, a ratio of the max ADC voltage with the max sensing voltage is then used to find the actual used resolution.

Therefore, $D_{max} = 2^{16} \times V_{sense, max} / V_{ADC, max}$.

Finally, using $Res = I_{max} / D_{max}$, and substituting the previous equation, $Res = I_{max} / (2^{16} \times V_{sense, max} / V_{ADC, max})$ in Amps.

