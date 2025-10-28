# Decoupling Capacitors
The high impedance of the PDN at high frequency currents can cause [[Crosstalk]] and [[EMI]] issues. Must ensure stability of power rails by using capacitors as a low impedance path for these high frequency currents. These capacitors **decouple** the high and low frequency currents so only the low frequency currents flow in the PDN.

To find the bandwidth of the PDN, use the rule of thumb, $BW = 0.35 / t_{rise}$. Example of the 0.35 constant calculation shown [here](https://www.fluke.com/en-gb/learn/blog/oscilloscopes/what-is-the-relationship-between-oscilloscope-bandwidth-and-waveform-rise-time). Rise time is in seconds and is defined as the time required for a signal to move from 10% to 90% of its waveform. Bandwidth is in Hz and it is the 3dB bandwidth. This gives an idea of what frequencies to expect in the PDN.

Looking at the [[Ideal Capacitor]] model, it is observed that the ESL doesn't allow a capacitor to be as low impedance at high frequencies. For this reason, it is important to minimise the inductance on a decoupling capacitor by placing it as close to the IC as possible. This reduces the circuit impedance, and therefore the voltage drop across that impedance, before it reaches the desired device. Therefore, they minimise the effect of high frequency changes on the device, thus appearing as it's removing noise.  Also choose the smallest body size possible to minimise the ESL.

Think of $Z_{s} = 100 \Omega$ @ 100 kHz without any decoupling and by adding a parallel impedance $Z_{c}$ where $C = 10 uF$, therefore, $Z_{s} || Z_{c} \approx 0$ (Nice SO answer to this [here](https://electronics.stackexchange.com/a/186483).)

Another way of thinking about it is the high $di/dt$ caused by the inductive properties of traces and components. This induces a voltage across this inductance which can be a problem in high $di/dt$. For example, if 1A switches in 1ns (so $di/dt$ is 1A/1ns) and the inductance is 1nH, then there will be 1V induced across the inductive path. This will only be the case during the high $di/dt$ event.

Some general rules are that decoupling caps should be placed as close as possible to the component being decoupled to minimise loop inductance.Place the smallest one the closest to the IC. Usually rated for double the voltage rail, e.g. $V_{CC} = 5V$, Decoupling Cap. $C = 1 nF$, $10 V$ - this is to have enough headroom to handle spikes.

## Choosing a Value
([Source](https://youtu.be/ARwBwHZESOY?si=qKQYR6apqNlgp4sj))
Using the capacitor current equation,
$$I = C \frac{dV}{dt}$$
and rearranging,

$$C = I \frac{dt}{dV}$$
so a current draw of $I$ with a capacitor voltage change $dV$ in a length of time $dt$, will give us the capacitance $C$ that we can expect this behaviour. For example, 0.4 A draw is required over the rising edge which is 1ns. We would also like the voltage drop to be 0.4V. Therefore,

$$C = 0.4 \times \frac{1 \times 10^{-9}}{0.4} = 1nF$$
therefore, more than $1nF$ capacitance will keep the voltage drop below 0.4V. 

[Proper decoupling practices, and why you should leave 100nF behind](https://codeinsecurity.wordpress.com/2025/01/25/proper-decoupling-practices-and-why-you-should-leave-100nf-behind/)