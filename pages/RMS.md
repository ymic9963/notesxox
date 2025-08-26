# RMS
RMS calculations for various waves.

- Sinusoidal waves,
	- Using peak values, $RMS = \frac{1}{\sqrt{2}}P = 0.707 P$.
	- Using peak-peak values, $RMS = \frac{1}{2\sqrt{2}}PP$.
	- Using average values, $RMS = \frac{\pi}{2\sqrt{2}}AVG$.
- Triangle waves,
	- Using peak values, $RMS = \sqrt{\frac{D}{3}}P$.
		- Where $RMS = \frac{1}{\sqrt{3}}P$, at 100% duty cycle.
		- Duty cycle $D = \frac{t_{on}}{t_{on} + t_{off}}$.
	- Sources,
		- [RF cafe.com](https://www.rfcafe.com/references/electrical/triangle-wave-voltage-conversion.htm)
		- [Mastering Electronics Design](https://masteringelectronicsdesign.com/how-to-derive-the-rms-value-of-a-triangle-waveform/)
- Square wave,
	- Using peak values, $RMS = \sqrt{D}P$.
	- If a bipolar square wav, it is $RMS = P$.
	- Sources,
		- [Mastering Electronics Design](https://masteringelectronicsdesign.com/how-to-derive-the-rms-value-of-pulse-and-square-waveforms/)