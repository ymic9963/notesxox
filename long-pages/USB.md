# USB
**Universal Serial Bus**

Newest connector is [[USB-C]]

Maximum data rate for each specification,
| Specification  | Data rate name  | Maximum transfer rate |
|--|--|--|
| USB1.0 and USB 1.1  | Low Speed/Full Speed  | 1.5 Mbps/12 Mbps |
| USB 2.0  | High Speed  | 480 Mbps |
| USB 3.0  | SuperSpeed  | 5 Gbps |
| USB 3.1  | SuperSpeed+  | 10 Gbps |

- Good to use ESD protection on the USB lines (Vbus and D+/-).
	- e.g. bi-directional [[TVS Diodes]] like the CDSOT23-T05LC-Q for Vbus and the TPD2E2U06 for D+/-.
- Series [[Terminating Resistors]] to reduce [[Signal Ringing]].

### Specification
- [USB 2.0 Specification Folder](../assets/usb_20_20240927)
	- [(PDF) USB 2.0 Specification](..\assets\usb_20_20240927\usb_20.pdf)
- [(PDF) High-Speed Layout Guidelines for Signal Conditioners and USB Hubs](..\assets\slla414.pdf)
- [(PDF) ESD and Surge Protection for USB Interfaces](..\assets\slvaf82b.pdf)