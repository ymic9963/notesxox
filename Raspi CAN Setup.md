# Raspi CAN Setup
Method for setting up a Raspi for CAN with CANBOB (which uses the MCP2515). The steps should be similar for any type of SPI CAN Raspi setup.

The guide was written in this OS verion,
```
rupi@rupi:~ $ uname -a
Linux rupi 6.1.21-v8+ #1642 SMP PREEMPT Mon Apr  3 17:24:16 BST 2023 aarch64 GNU/Linux
```

## Pins Used
The table below uses the GPIO/BCM pin numbers and **NOT** the physical board numbers. It lists the Raspi pins, their function, and where they connect to on the CANBOB J8 input header.

|GPIO Pin|Function|CANBOB J8 Pin|
|--------|--------|-------------|
|2       |5V      |6            |
|6       |GND     |7/8          |
|8       |CS0     |4            |
|9       |MISO    |3            |
|10      |MOSI    |2            |
|11      |CLK     |1            |
|12      |INT     |5            |


## Raspi Setup
Update and upgrade your setup, and also install `can-utils`.
```
sudo apt-get update
sudo apt-get upgrade
sudo apt-get install can-utils
```
Edit your `/boot/config,txt` file and first uncomment this line,
```
#dtparam=spi=on
```
by removing the `#`. Also add below it this line to enable the `mcp2515-can0` Device Tree overlay,

```
dtoverlay=mcp2515-can0,oscillator=16000000,interrupt=12
```
This enables it on SPI0 with an oscillator frequency of 16MHz and with GPIO12 as the interrupt pin. CANBOB uses a 16MHz crystal on the MCP2515, which is why this value is used.

You can see your Raspi's supported overlays by having a look at `/boot/overlays /README`. On older Raspi versions the line below was also needed, but is not necessary for newer versions,
```
dtoverlay=spi-bcm2835-overlay
```
Save the `config.txt` file and reboot with `sudo reboot now`. For debugging purposes you can view the logs of the device trees by doing,
```
sudo vcdbg log msg
```
and you should see something along the lines of,
```
dtparam: spi=on
brfs: File read: 2173 bytes
brfs: File read: /mfs/sd/overlays/mcp2515-can0.dtbo
Loaded overlay 'mcp2515-can0'
```
Remember to reboot after you've made any changes to the config file so that your logs are up to date with the new settings. After rebooting if you do,
```
sudo ip link show can0
```
You should see something along the lines of,
```
3: can0: <NO-CARRIER,NOARP,UP,ECHO> mtu 16 qdisc pfifo_fast state DOWN mode DEFAULT group default qlen 10
    link/can
```
which means that you've setup CAN correctly!

## Testing
To test the connection, connect a CAN to Serial module (this could be another CANBOB), and open a CANHacker instance (or any software that can read CAN from COM ports). Make sure your CAN-Serial module is correctly connected and detected by your CAN reader software.

You need to set up the connection first by doing,
```
sudo ip link set can0 up type can bitrate 1000000
```
which sets up the SPI0 CAN connection at a bitrate of 1 Mb/s. Make sure you set up your CAN reader software to this bitrate as well

To send random packets **FROM** the Raspi, to your CAN-Serial interface, use this command,
```
cangen can0 -v
```
If the connection is setup correctly then you should see the connections on your CAN reader software.

To read incoming CAN messages and output to the console use,
```
candump can0
```
If the connection is setup correctly you should see the CAN messages you send through your CAN-Serial interface to the Raspi.

## Troubleshooting
If there are any problems of course make sure that you connect everything correctly first. Also make sure that you are sending and receiving data at the correct Baud rate. If using CANBOB then the Baud rate for the CAN-Serial connection is 1Mb/s.

([Source](https://forums.raspberrypi.com/viewtopic.php?t=141052))
