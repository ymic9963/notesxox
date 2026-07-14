# Transistors
Notes on transistors.

- [[MOSFET]]
- [[BJT]]
- [[IGBT]]

## Comparison
[[BJT]],
- High voltage
- Low current
- Low switching speed
- Current driven therefore harder to drive
- Cheaper
- Not easily damaged by ESD
- Easy to bias (?)
- Negative temperature coefficient
- Low current applications
	  
[[MOSFET]],
- Low voltage
- High current
- High switching speed
- Voltage driven therefore easier to drive
- More expensive
- Easily damaged by ESD
- Difficult to bias (?)
- Positive temperature coefficient
- High current high frequency applications
	  
Getting the high voltage required to fully turn on a FET can sometimes be difficult, therefore a current-driven switch like a BJT might be better in some cases.

BJTs technically can switch faster than FETs.
  
A BJT also needs a max of $V_{BE} = 0.7V$ to fully open, whereas a MOSFET needs the specified $V_{GS(TH)}$ to open. This is why a BJT is a current controlled device, and a MOSFET is a voltage controlled device.


- [Circuit Digest](https://circuitdigest.com/article/understanding-the-difference-between-bjt-and-mosfet-and-how-to-select-the-right-one-for-your-designs)
- [(Electronics SE) When is a MOSFET more appropriate as a switch than a BJT?](https://electronics.stackexchange.com/questions/13079/when-is-a-mosfet-more-appropriate-as-a-switch-than-a-bjt)
