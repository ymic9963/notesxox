# SPI
- **Serial Peripheral Interface**
- Uses 4 connections usually,
	- CLK or SCK :: Clock.
	- MOSI or COPI :: Master Out Slave In/Controller Out Peripheral In/Main Out Subnode In.
	- MISO or CIPO :: Master In Slave Out/Controller In Peripheral Out/Main In Subnode Out.
	- CS or SS :: Chip select.
	- Occasionally uses an INT interrupt connection.
- Transactions depend on the datasheet of the peripheral in question.
- Usually CS starts high, then goes low for the transaction.
	- Make sure it obeys the time delays specified in the datasheet!
- Check clock polarity (CPOL), which checks if the clock idles high or idles low.
- Check clock phase (CPHA) which decides if the data is sampled on the rising/falling edge and when it is shifted out.
- Check if MISO/MOSI should be idle high or idle low.

| SPI Mode|CPOL| CPHA | Clock Polarity (Idle)| Clock Phase Used to Sample and/or Shift the Data |
|--|--|--|--|--|
| 0 | 0 | 0 | Logic low | Data sampled on rising edge and shifted out on the falling edge |
| 1 | 0 | 1 | Logic low | Data sampled on the falling edge and shifted out on the rising edge |
| 2 | 1 | 0 | Logic high | Data sampled on the falling edge and shifted out on the rising edge |
| 3 |1 |1 |Logic high |Data sampled on the rising edge and shifted out on the falling edge |

([Source](https://www.analog.com/en/resources/analog-dialogue/articles/introduction-to-spi-interface.html))