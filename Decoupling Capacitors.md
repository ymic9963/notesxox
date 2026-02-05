# Decoupling Capacitors
Notes on decoupling caps. They are essentially an RC low-pass filter, see [[Filter Circuits]].

## Problem
The high impedance of the PDN at high frequency currents can cause [[Crosstalk]] and [[EMI]] issues. Must ensure stability of power rails by using capacitors as a low impedance path for these high frequency currents. These capacitors **decouple** the high and low frequency currents so only the low frequency currents flow in the PDN.

## PDN Bandwidth
To find the bandwidth of the PDN, use the rule of thumb, $BW = 0.35 / t_{rise}$. Example of the 0.35 constant calculation shown [here](https://www.fluke.com/en-gb/learn/blog/oscilloscopes/what-is-the-relationship-between-oscilloscope-bandwidth-and-waveform-rise-time). Rise time is in seconds and is defined as the time required for a signal to move from 10% to 90% of its waveform. Bandwidth is in Hz and it is the 3dB bandwidth. This gives an idea of what frequencies to expect in the PDN.

## More Analysis of the Problem
Think of $Z_{s} = 100 \Omega$ @ 100 kHz without any decoupling and by adding a parallel impedance $Z_{c}$ where $C = 10 uF$, therefore, $Z_{s} || Z_{c} \approx 0$ (Nice SO answer to this [here](https://electronics.stackexchange.com/a/186483).)

Another way of thinking about it is the high $di/dt$ caused by the inductive properties of traces and components. This induces a voltage across this inductance which can be a problem in high $di/dt$. For example, if 1A switches in 1ns (so $di/dt$ is 1A/1ns) and the inductance is 1nH, then there will be 1V induced across the inductive path. This will only be the case during the high $di/dt$ event.

## General Rules
Some general rules are that decoupling caps should be placed as close as possible to the component being decoupled to minimise loop inductance. Place the smallest one the closest to the IC.

They should be usually rated for double the voltage rail, e.g. $V_{CC} = 5V$, Decoupling Cap. $C = 1 nF$, $10 V$ - this is to have enough headroom to handle spikes and to increase lifetime.

The decoupling capacitors should ideally be the largest value possible, in smallest size. Price also plays a factor where 100n caps are cheaper than 1u. With this information, when deciding on what package and value to use, you must then use that package and value for the rest of the decoupling capacitors. This decreases the supply ripple by having only the expected dip at the capacitor's resonant frequency. ([Source](https://youtu.be/TpXvac1Y3h0?si=HAyn6AWiHpUf5o32))

## Examining the Ideal Capacitor Model
Looking at the [[Ideal Capacitor]] model, it is observed that the ESL doesn't allow a capacitor to be as low impedance at high frequencies. For this reason, it is important to minimise the inductance on a decoupling capacitor by placing it as close to the IC as possible. This reduces the circuit impedance, and therefore the voltage drop across that impedance, before it reaches the desired device. Therefore, they minimise the effect of high frequency changes on the device, thus appearing as it's removing noise.  Also choose the smallest body size possible to minimise the ESL.

## Choosing A Value Using Equations
([Source](https://youtu.be/ARwBwHZESOY?si=qKQYR6apqNlgp4sj))
Using the capacitor current equation,
$$I = C \frac{dV}{dt}$$
and rearranging,

$$C = I \frac{dt}{dV}$$
so a current draw of $I$ with a capacitor voltage change $dV$ in a length of time $dt$, will give us the capacitance $C$ that we can expect this behaviour. For example, 0.4 A draw is required over the rising edge which is 1ns. We would also like the voltage drop to be 0.4V. Therefore,

$$C = 0.4 \times \frac{1 \times 10^{-9}}{0.4} = 1nF$$
therefore, more than $1nF$ capacitance will keep the voltage drop below 0.4V. 

[Proper decoupling practices, and why you should leave 100nF behind](https://codeinsecurity.wordpress.com/2025/01/25/proper-decoupling-practices-and-why-you-should-leave-100nf-behind/)
## Notes on The Myth of Three Capacitor Values
Values of 10 uF, 1 uF, and 0.1 uF were historically used.

When using THT (leaded caps), they have low Impedance at high frequency, choose a small cap value and small size. If we want the lowest impedance at low frequency as well as the lowest impedance at high frequency, a common practice has been to add two or three capacitors in parallel, where a large value capacitor provides the low impedance at low frequency and a small value capacitor provides the low impedance at high frequency. The parallel combination leverages the best of both configurations. This is **NOT** the case with MLCCs.

For MLCCs, the inductance can be brought down by having multiple vias in parallel. When three different value capacitors with the same ESL are combined in parallel, two parallel resonance peaks are generated between their self-resonant frequencies (read about **parallel resonance circuit**). Designing a Power Distribution Network (PDN), means to keep the impedance profile at the IC flat and low. Reduce the resonance peaks by adding more capacitance and reduce loop inductance, by having capacitors close to power source and pins. Make sure to sculpt impedance profile by using the appropriate capacitor values. MLCC decoupling capacitors should always be the second components placed on the board.
([Source](https://www.signalintegrityjournal.com/articles/1589-the-myth-of-three-capacitor-values))
[Another greate article about this](https://codeinsecurity.wordpress.com/2025/01/25/proper-decoupling-practices-and-why-you-should-leave-100nf-behind/)

###### Testing this using Signal Chain Explorer
- Used as many series LRC shunts as desired,
- Capacitor values got from the provided [PSpice simulation files by Wurth for their MLCC caps](https://www.we-online.com/en/components/products/pbs/capacitors/multilayer_ceramic_chip_capacitors/mlcc_general_purpose/articles).
- Rounded cap. specs used are below (0805),
  
| Cap. | ESL | ESR | C |
|--|--|--|--|
|C_1| 416 pH | 3 mOhms | 10 uF |
|C_2| 250 pH | 8 mOhms | 1 uF |
|C_3| 375 pH | 16 mOhms | 100 nF |

- Using 3 different capacitor values,
  ![image.png](assets/image_1726485240791_0.png)
- Using the same capacitor values,
  ![image.png](assets/image_1726485293341_0.png)
- Inputted the values in the LRC shunts, pressed solve, then "Bode Chart" on the right.
- 50 Ohms at $V_{S}$.

