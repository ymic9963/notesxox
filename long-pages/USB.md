# USB
**Universal Serial Bus**

- Most basic setup with a [[USB to Serial IC]] (e.g. CH40) would be with only D+/- (both sides), $V_{BUS}$ and $GND$.
- Good to use bi-directional [[TVS Diodes]] for ESD protection on the USB lines (Vbus and D+/-).
- Series [[Terminating Resistors]] to reduce [[Signal Ringing]].
- Downstream Facing Port (**DFP**): Sources power to $V_{BUS}$, can be considered the host. Found in e.g. docking station.
- Upstream Facing Port (**UFP**): Connects to the host, sinks $V_{BUS}$. Found in e.g. monitors.
- Dual-Role Data (**DRD**) port : Can operate as either DFP or UFP. Found in e.g. laptops.
- [[USB Hub IC]] are used to make USB Hubs.
- [[USB to Multi-purpose]] ICs exist to convert other comms busses to USB.

## Connectors 
[[USB-C]]

## Standards
Maximum data rate for each specification,
| Specification  | Data rate name  | Maximum transfer rate |
|--|--|--|
| USB1.0 and USB 1.1  | Low Speed/Full Speed  | 1.5 Mbps/12 Mbps |
| USB 2.0  | High Speed  | 480 Mbps |
| USB 3.0  | SuperSpeed  | 5 Gbps |
| USB 3.1  | SuperSpeed+  | 10 Gbps |

Notes on,
[[USB 2.0]]
[[USB 3.0]]

### Application Notes
[(PDF) High-Speed Layout Guidelines for Signal Conditioners and USB Hubs](..\assets\slla414.pdf)
[(PDF) ESD and Surge Protection for USB Interfaces](..\assets\slvaf82b.pdf)

## MPNs
Parts I've used that seem to work,

- CDSOT23-T05LC-Q for Vbus and the TPD2E2U06 for D+/-.
- DX07S016JA1R1500 for a USB-C 2.0 connector. 