# CAN
Controller Area Network bus, or CAN bus.

Mainly used it automotive since it multiplexes data into frames.

Differential pairs and requires termination.

## Controllers
- MCP2515, SPI CAN Controller.

## Transceivers
- [MCP2551][], The classic
- [ATA6561][], Modern alternative to the MCP2551. Great because you can set the voltage the data gets received at, whereas in the MCP2551 you would need some voltage translation.

[ATA6561]: https://ww1.microchip.com/downloads/en/DeviceDoc/ATA6560-ATA6561-High-Speed-CAN-Transceiver-DS20005991A.pdf
[MCP2551]: https://ww1.microchip.com/downloads/en/devicedoc/20001667g.pdf
