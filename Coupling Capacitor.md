# Coupling Capacitors
Used to remove the [[DC Offset]] of a signal, which is called AC coupling. Is essentially a high-pass filter where you use the desired cutoff frequency to calculate its value. For audio, a rule of thumb is to choose a cutoff frequency 10 times less than the last desired frequency component, so at $20 Hz$ you would choose $2 Hz$.

$$
C = 1/2{\pi}Rf_{c}
$$

([Source](https://www.tycorun.com/blogs/news/coupling-capacitor))
