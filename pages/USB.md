# USB
**Universal Serial Bus**

- Most basic setup with a [[USB to Serial IC]] (e.g. CH40) would be with only D+/- (both sides), $V_{BUS}$ and $GND$.
- Good to use bi-directional [[TVS Diodes]] for ESD protection on the USB lines (Vbus and D+/-).
    - e.g. the TPD2E2U06 for D+/- and either DESD5V0S1BA or CDSOT23-T05LC-Q on $V_{BUS}$.
- Series [[Terminating Resistors]] to reduce [[Signal Ringing]].
- [[USB Hub IC]] are used to make USB Hubs.
- [[USB to Multi-purpose]] ICs exist to convert other comms busses to USB.

## Definitions
- Downstream Facing Port (**DFP**): Sources power to $V_{BUS}$, can be considered the host. Found in e.g. docking station.
- Upstream Facing Port (**UFP**): Connects to the host, sinks $V_{BUS}$. Found in e.g. monitors.
- Dual-Role Data (**DRD**) port : Can operate as either DFP or UFP. Found in e.g. laptops.

## Connectors 
- USB Type-A,
    - Big OG boy
- USB Type-C
    - Newest USB connector.
    - Reversible.
    - When using USB PD with USB-C, it is common to place an eMarker chip like the [HUSB332B](https://www.hynetek.com/uploadfiles/site/219/news/ed9081d7-3285-4f37-85fd-ee7b02b9768a.pdf).
    - DX07S016JA1R1500 for a USB-C 2.0 connector. 

## Standards
Maximum data rate for each specification,
| Specification  | Data rate name  | Maximum transfer rate |
|--|--|--|
| USB1.0 and USB 1.1  | Low Speed/Full Speed  | 1.5 Mbps/12 Mbps |
| USB 2.0  | High Speed  | 480 Mbps |
| USB 3.0  | SuperSpeed  | 5 Gbps |
| USB 3.1  | SuperSpeed+  | 10 Gbps |

## Specifications
- [USB 2.0 Specification Folder](../assets/usb_20_20240927)
	- [(PDF) USB 2.0 Specification](..\assets\usb_20_20240927\usb_20.pdf)
- [USB Type-C Specification](..\assets\USB Type-C Spec R2.0 - August 2019.pdf)
 
## USB 3.0
- **SBU**: Low-speed, used only for Alternate Mode and accessory mode, e.g. audio data.
- **CC**: Used to detect the cable and its orientation using pull-up/down resistors.
	- With USB PD, CC lines can communicate higher power levels and **Alternate Mode**.
	- [TI](https://www.ti.com/interface/usb/type-c-and-power-delivery/products.html#1241=CC%20controller&) has IC chips for PD and CC control.
	- For a UFP, best practice to sink the CC pins with two 5.1k resistors. (Sources [here](https://www.eevblog.com/forum/projects/usb-c-to-micro-usb-what-do-i-do-for-the-cc-pins/), [here](https://www.scorpia.co.uk/2019/06/28/pi4-not-working-with-some-chargers-or-why-you-need-two-cc-resistors/))
- $V_{BUS}$: supply, from 5 V to 20 V.
- **TX/RX**: SuperSpeed data lines.
- **D+/-**: USB 2.0 (480 Mbps) data lines.

### Alternate Mode
- Created to remove the need for certain cables in consumer devices.
- Negotiated using a vendor defined message on the CC line.
- Can do USB PD simultaneously.
- USB PD PHY and USB PD manager are required since Alternate Mode is negotiated the same way as USB PD.

## Application Notes
[(PDF) High-Speed Layout Guidelines for Signal Conditioners and USB Hubs](..\assets\slla414.pdf)
[(PDF) ESD and Surge Protection for USB Interfaces](..\assets\slvaf82b.pdf)

## Sources
- [Wikipedia](https://en.wikipedia.org/wiki/USB-C)
- [Microchip](https://developerhelp.microchip.com/xwiki/bin/view/applications/usb/typec-features/cc-vconn-signals/)
- [(PDF) A Primer on USB Type-C® and USB Power Delivery Applications and Requirements](../assets/slyy109b.pdf)
- [All About Circuits](https://www.allaboutcircuits.com/technical-articles/introduction-to-usb-type-c-which-pins-power-delivery-data-transfer/)