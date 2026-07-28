# Compensation Networks
A frequency compensation technique Used to ensure [[Operational Amplifiers]] and [[DC to DC Converter]] have stability by creating an additional network of poles. This moves the gain curve to the left so that at unity gain the phase shift is less than $360 \degree$. 

In op-amps the inverting input adds another $-180 \degree$ therefore the phase shift at unity gain must be less than $-180 \degree$. 

Also called dominant pole compensation.

Downside is that the desired gain is at a lower frequency, which reduces the bandwidth.

Sources,
- [Microchip](https://developerhelp.microchip.com/xwiki/bin/view/products/amplifiers-linear/operational-amplifier-ics/introduction/compensation-network/)
	  
- [(XLSX) Compensation Network Helper Spreadsheet](assets/compensation-network.xlsx)
- [(PDF) Understanding Compensation Network](assets/slva503a.pdf)
- [(PDF) Step-by-Step Process to Calculate a DC-to-DC Compensation Network](assets/step-by-step-process-to-calculate-a-dc-to-dc-compensation-network.pdf)
- [(PDF) Every Amplifier is Waiting to Oscillate and Every Oscillator is Waiting to Amplify](assets/acqt1025.pdf)
