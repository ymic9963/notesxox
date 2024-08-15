# USB-C
	- Most basic setup with a USB to serial chip (e.g. CH40) would be with only D+/D- (both sides), V_{BUS} and GND.
	- Plug does not have 2 x D+/D-.
	- Receptacle A and B pin layouts are shown below, reason for the different placements is so that it's reversible.
	- [USB Hubs & Controller](https://www.ti.com/interface/usb/hubs-controllers/products.html#1241=Transceiver&) ICs by TI create protection between the potentially high V_{BUS} line and the other 5 V lines (i.e. SBU, CC, etc,).
	- Downstream Facing Port (**DFP**): Sources power to V_{BUS}, can be considered the host. Found in e.g. docking station.
	- Upstream Facing Port (**UFP**): Connects to the host, sinks V_{BUS}. Found in e.g. monitors.
	- Dual-Role Data (**DRD**) port : Can operate as either DFP or UFP. Found in e.g. laptops.
- ## Pin Layouts
- | **Pin** | **Name** | **Description** ||
  |A1| GND| Ground return||
  |A2| SSTXp1 ("TX1+") | SuperSpeed differential pair 1, transmit, positive ||
  |A3| SSTXn1 ("TX1-") | SuperSpeed differential pair 1, transmit, negative ||
  | A4| VBUS| Bus power ||
  | A5| CC1| Configuration channel||
  | A6| D+| USB 2.0 differential pair, position 1, positive|| 
  | A7| D- | USB 2.0 differential pair, position 1, negative||
  | A8| SBU1| Sideband use (SBU)||
  | A9| VBUS| Bus power ||
  | A10| SSRXn2 ("RX2-")| SuperSpeed differential pair 4, receive, negative|| 
  | A11 | SSRXp2 ("RX2+")| SuperSpeed differential pair 4, receive, positive||
  | A12| GND| Ground return||
- | **Pin** | **Name** | **Description** ||
  |B1| GND| Ground return||
  |B2| SSRXp1 ("RX1+") | SuperSpeed differential pair 2, receive, positive ||
  |B3| SSRXn1 ("RX1-") | SuperSpeed differential pair 2, receive, negative ||
  | B4| VBUS| Bus power||
  | B5| SBU2| Sideband use ||
  | B6| D-| USB 2.0 differential pair, position 1, positive|| 
  | B7| D+ | USB 2.0 differential pair, position 1, negative||
  | B8| CC2| Configuration channel||
  | B9| VBUS| Bus power ||
  | B10| SSTXn2 ("TX2-")| SuperSpeed differential pair 3, transmit, negative|| 
  | B11 | SSTXp2 ("TX2+")| SuperSpeed differential pair 3, transmit, positive||
  | B12| GND| Ground return||
- **SBU**: Low-speed, used only for Alternate Mode and accessory mode, e.g. audio data.
- **CC**: Used to detect the cable and its orientation using pull-up/down resistors.
	- With USB PD, CC lines can communicate higher power levels and **Alternate Mode**.
	- [TI](https://www.ti.com/interface/usb/type-c-and-power-delivery/products.html#1241=CC%20controller&) has IC chips for PD and CC control.
	- For a UFP, best practice to sink the CC pins with two 5.1k resistors. (Sources [here](https://www.eevblog.com/forum/projects/usb-c-to-micro-usb-what-do-i-do-for-the-cc-pins/), [here](https://www.scorpia.co.uk/2019/06/28/pi4-not-working-with-some-chargers-or-why-you-need-two-cc-resistors/))
- **V_{BUS}**: supply, from 5 V to 20 V.
- **TX/RX**: SuperSpeed data lines.
- **D+/-**: USB 2.0 (480 Mbps) data lines.
- ## Alternate Mode
- Created to remove the need for certain cables in consumer devices.
- Negotiated using a vendor defined message on the CC line.
- Can do USB PD simultaneously.
- USB PD PHY and USB PD manager are required since Alternate Mode is negotiated the same way as USB PD.
-
- ## Sources
- [Wikipedia](https://en.wikipedia.org/wiki/USB-C)
- [Microchip](https://developerhelp.microchip.com/xwiki/bin/view/applications/usb/typec-features/cc-vconn-signals/)
- [(PDF) A Primer on USB Type-C® and USB Power Delivery Applications and Requirements](../assets/slyy109b.pdf)
- [All About Circuits](https://www.allaboutcircuits.com/technical-articles/introduction-to-usb-type-c-which-pins-power-delivery-data-transfer/)