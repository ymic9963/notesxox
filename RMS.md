# RMS
RMS calculations for various waves.

- Sinusoidal waves,
	- Using peak ($P$) values, $RMS = \frac{P}{\sqrt{2}} = 0.707P$.
	- Using peak-peak ($PP$) values, $RMS = \frac{PP}{2\sqrt{2}}$.
	- Using average ($AVG$) values, $RMS = \frac{AVG \times \pi}{2\sqrt{2}}$.
- Triangle waves,
	- Using peak values, $RMS = \sqrt{\frac{D}{3}} \times P$.
		- Where $RMS = \frac{1}{\sqrt{3}} \times P$, at 100% duty cycle.
		- Duty cycle $D = \frac{t_{on}}{t_{on} + t_{off}}$.
	- Sources,
		- [RF cafe.com](https://www.rfcafe.com/references/electrical/triangle-wave-voltage-conversion.htm)
		- [Mastering Electronics Design](https://masteringelectronicsdesign.com/how-to-derive-the-rms-value-of-a-triangle-waveform/)
- Square wave,
	- Using peak values, $RMS = \sqrt{D} \times P$.
	- If a bipolar square wav, it is $RMS = P$.
	- Sources,
		- [Mastering Electronics Design](https://masteringelectronicsdesign.com/how-to-derive-the-rms-value-of-pulse-and-square-waveforms/)
