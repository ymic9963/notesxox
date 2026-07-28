# Mains Filter
Also called a power line filter, or a line filter.

A mains filter is required to filter out the noise coming from the [[Mains Power]] but also to limit the noise being sent to the mains. The filter is a passive stage and therefore has no input or output side technically. The inductors are also what determine the acceptable currents for the device.

[Wurth Mains Filter Diagram](https://www.we-online.com/en/components/productnavigator/mains-filter)

![filter.png](assets/filter.png)

## Components
### Input
For a good mains filter you need a good input terminal, which can be a screw terminal.

### Fuse
Then you also need a fuse able to withstand the current rating of the system.

### Surge Protection
A [[MOV]] is then also used across the input terminals to protect against surges/voltage spikes.

### X Capacitors
[[Safety Capacitor#Class-X Capacitors]] are used between live and neutral for differential mode noise filtering. One is usually enough but two are also oftern used. X1 is before the common mode choke and X2 is after.

Typical values are 0.1 to 1 uF.

### Common Mode Noise Filtering
An [[Inductors]] is used as a common mode choke to filter out common mode noise. Forms a pi-filter with the X capacitors. Often is a [[Ferrite Beads]].

Typicall between 1 and 10 mH.

### Y Capacitors
[[Safety Capacitor#Class-Y Capacitors]] are used between live/neutral and earth for common mode noise filtering. Two are commonly used after the common mode chokes.

Y Capacitors would have their value chosen based on the required leakage current $I_{lkg}$ of the device. Therefore $Z = V_{ACrms} / I_{lkg}$,
$$
    I_{lkg} = 230 / ( \frac{1}{2\pi 50 C_{Y1/2}}) = 230 \times 2\pi \times 50 \times C_{Y1/2}
$$
Optionally multiply by 1.2 or 1.1 for capacitor tolerances.


### Differential Mode Noise Filtering
Inductors are also placed as differential noise filters individually on live and neutral.


(Source: EMC for Systems and Installations - Tim Williams and Keith Armstrong)
[IET Earth Leakage](https://electrical.theiet.org/wiring-matters/years/2021/85-may-2021/back-to-the-forum-earth-leakage/)

## Links
- [Homemade circuits.com](https://www.homemade-circuits.com/mains-220-v-ac-filter-circuit/)
