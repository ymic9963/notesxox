## Sensor Bandwidth
	- Sensor BW > Freq. of "Motion" => Good output
	- Sensor BW = Freq. of "Motion" => Output at -3 dB
	- Sensor BW < Freq. of "Motion" => Bad output
	- [ESE Question](https://electronics.stackexchange.com/questions/437616/determining-sensor-bandwidth)
	- Was looking at the [ACS723 Datasheet](https://cdn.sparkfun.com/assets/d/0/0/5/e/ACS723-Datasheet.pdf)
	- Higher BW means better resolution but can lead to higher noise (high frequencies).
	- Examples,
		- Using a step signal (flat freq. response or all of the frequencies), passing it through a 80 kHz bandwidth filter, smoothes it out.