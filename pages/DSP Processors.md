- **Try to make the EE580 project....**
- {{renderer :kanban_66295c54-6655-4a66-966e-9ad6a9127880}}
	- tasks
		- TODO Find bitrates and SNR
		- TODO What is DMA?
		- TODO What is Sigma-Delta modulation?
		- TODO Figure out requirements
		- TODO What is I2S?
		- DOING Deciding on chip
		  :LOGBOOK:
		  CLOCK: [2024-04-24 Wed 20:24:48]
		  CLOCK: [2024-04-24 Wed 20:24:53]--[2024-04-29 Mon 17:02:50] =>  116:37:57
		  CLOCK: [2024-04-29 Mon 17:02:58]
		  :END:
-
- ## Requirements
	- ADC and DAC
	- WiFi?
	- Eval board with audio in/out
	- Good SNR
	- Above 24-bit resolution
-
- ## TI DSP
	- |ID|Model|Description|Link|Buy|
	  |--|--|--|--|--|
	  |1|TMDX5505EZDSP|C5505 eZdsp™ USB Stick Development Tool|[link](https://www.ti.com/tool/TMDX5505EZDSP)|[order](https://www.digikey.co.uk/en/products/detail/texas-instruments/TMDX5505EZDSP/2127652)|
	  |2|TMDX5515EZDSP|C5515 eZDSP USB Stick Development Tool|[link](https://www.ti.com/tool/TMDX5515EZDSP)|[order](https://www.digikey.co.uk/en/products/detail/texas-instruments/TMDX5515EZDSP/2217362)|
	  |3|TMDSLCDK6748|TMS320C6748 DSP development kit (LCDK)|[link](https://www.ti.com/tool/TMDSLCDK6748?login-check=true)|[order](https://www.mouser.co.uk/ProductDetail/Texas-Instruments/TMDSLCDK6748?qs=B%252B1bdHOmWBMnuDqa5VDS%2FQ%3D%3D)|
	  |4|TMDSLCDK138|OMAP-L138 development kit (LCDK)| [link](https://www.ti.com/tool/TMDSLCDK138)| [order](https://www.mouser.co.uk/ProductDetail/Texas-Instruments/TMDSLCDK138?qs=B%252B1bdHOmWBPS7fyl15wnVA%3D%3D)|
	- **1** and **2** use the C5000 chip, which may be worth getting because it's cheaper?
	- **4** is the actual board we used with different peripherals!
	- **3** is **4** without the ARM core.
- ## Teensy DSP
	- Some people used the [Teensy 4.X](https://www.pjrc.com/store/teensy40.html) using the [audio adapter](https://www.pjrc.com/store/teensy3_audio.html); Tutorial [here](https://www.pjrc.com/store/audio_tutorial_kit.html)
	- Blackaddr audio seems to have used Teensy for products [here](http://blackaddr.com/products/) ([datasheet](http://www.blackaddr.com/manuals/TGA_Pro_MKII/TGA%20Pro%20MKII%20User%20Guide%20-%20v2.2.pdf))
	- Faust with Teensy [here](https://faustdoc.grame.fr/tutorials/teensy/)
	- What would be the benefits of other DSP chips?
- ## STM
	- [OWL Pedal mkII](https://www.rebeltech.org/product/owl-pedal-mkii/) uses STM. [OWL](https://www.openwarelab.org/) is Open Source/Hardware. Abandoned?
	  id:: 662ea55a-bf65-443c-b9be-9fec47be49ff
-
- ## ESP32
	- Faust tutorial for ESP32 [here](https://faustdoc.grame.fr/tutorials/esp32/)
	- Examples [here](https://github.com/LilyGO/TTGO-TAudio) and can use [ESP-ADF](https://github.com/espressif/esp-adf)
	- More products [here](https://www.espressif.com/en/products/devkits/esp-audio-devkits)
	- DAC details [here](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-reference/peripherals/dac.html)
		- 2 x 8-bit DACs
		- Only ESP32 and ESP32-S2 chips
	- Need to design an audio shield?
	- Better than Teensy?
	  collapsed:: true
		- Compared to the [Teensy 3.6/4.0 and their respective audio shields](https://faustdoc.grame.fr/tutorials/teensy),
		   these boards are MUCH cheaper, they're more powerful than the Teensy 
		  3.6 (dual core with a much higher clock) and most importantly, they have
		   enough RAM to run DSP algorithms with a large memory footprint such as 
		  reverbs, echos, etc. (which is relatively limited on the Teensy 3.6 and 
		  4.0). Finally, the ESP32 ecosystem is entirely open source (including 
		  its loader)! In many ways, they can compete with much more expensive 
		  dedicated audio platforms such as the BELA (<$150), etc.
	- Not an actual DSP chip and the dev boards that exist for audio are made for voice recognition stuff.
-
- ## Analogue Devices SHARC/Blackfinn
	- |ID|Model|Description|Link|Buy|
	  |--|--|--|--|--|
	  |1|ADSP-21478|Buy with [evaluation board](https://www.analog.com/en/resources/evaluation-hardware-and-software/evaluation-boards-kits/21479-ezlite.html#eb-overview)|[link](https://www.analog.com/en/products/adsp-21478.html)| -- |
	  |2|ADSP-21363| Buy with [evaluation board](https://www.analog.com/en/resources/evaluation-hardware-and-software/evaluation-boards-kits/21364-ezlite.html#eb-overview)|[link](https://www.analog.com/en/products/adsp-21363.html)| -- |
	  |3|ADAU1701|28/56-Bit Audio Processor, 2 x ADCs,4 x DACs|[link](https://www.analog.com/en/products/adau1701.html)|[order](https://www.mouser.co.uk/ProductDetail/Analog-Devices/EVAL-ADAU1701MINIZ?qs=WIvQP4zGanjZBUUvZxoIOg%3D%3D&mgh=1&vip=1&srsltid=AfmBOorTu4DjZkUsouDY5QyiksOQb9f_RcNyY0UObwV9fCW0k1j3KRozYJ0)|
	- Big pedal companies use these. Could be worth buying one but maybe should start with something else?
	- **REALLY** [expensive](https://www.mouser.co.uk/c/embedded-solutions/engineering-tools/embedded-processor-development-kits/development-boards-kits-other-processors/?core=SHARC)...
	- **3** looks very interesting
- ## FXCore
	- Audio Effects DSP, link [here](http://www.experimentalnoize.com/product_FXCore.php)
	- Successor (kind of) to the FV-1
	- Also uses its own assembly instruction set
-
- ## pi-Stomp Core
	- [Link](https://www.treefallsound.com/) - *pi for a pedal sounds strange and overengineered*
-
- ## pedalSHIELD DUE
	- [Link](https://www.electrosmash.com/pedalshield) with Arduino - *arduino is giaks*
-
- ## ElectroSmith Daisy
	- [Link](https://electro-smith.com/collections/daisy) - *constrictive?*
-
- ## Spin FV-1
	- [Spin FV-1](http://www.spinsemi.com/products.html) is a common starting point.
	- Lot of examples on the website and [elsewhere](https://mstratman.github.io/fv1-programs/)
	- Setting up VSCode for SpinASM [here](https://github.com/yann-ygn/vscode-spinasm)
	- Uses assembly? .spn files? Old and bad SNR?
-
- ## FPGA
	- enksro
-
- ## Microchip DSPICs
	- [Digital Signal Controllers](https://www.microchip.com/en-us/products/microcontrollers-and-microprocessors/dspic-dscs)
	- [Starter Kits](https://www.microchip.com/en-us/development-tools-tools-and-software/development-tools-category-explorer?category=accessories&subcategory=plug-inmodule-explorer16-explorer16-32)
	- [EXPLORER 16/32 DEVELOPMENT BOARD](https://www.microchip.com/en-us/development-tool/dm240001-2)
		- [User Guide](https://developerhelp.microchip.com/xwiki/bin/view/software-tools/mcu-dev-boards/exp16-32/)
	- [Plug-in Modules](https://www.microchip.com/en-us/development-tools-tools-and-software/development-tools-category-explorer?category=accessories&subcategory=plug-inmodule-explorer16-explorer16-32)
-
- ## Other
	- [This guy](https://www.thegearpage.net/board/index.php?threads/off-the-wall-question-about-pedal-dsp-chip-market-and-development.2460844/post-36868691) said a lot of cool stuff about what chips they used to use.
		- Copy-pasted here for archiving:
		  collapsed:: true
			- Between my work in college, 20 years at Analog Devices, and 18 years at 
			  Source Audio....I have had direct involvement in all aspects of the 
			  audio DSP revolution, especially the development of the technology and 
			  its use in pedals. No company has been a bigger player in audio DSP than
			  Analog Devices. What I express below may not be what everyone thinks is
			  right (or wants to hear), but at least I am speaking from experience.
			- **The beginning.** Processing audio in "real time" requires a 
			  processor that can keep up. Guitar players cant tolerate dropouts, 
			  glitches, latency, etc. General purpose processors used in computers 
			  were not up to this demanding task. In the mid 1980s, Analog Devices 
			  (ADI), Texas Instruments (TI), and Motorola (turned into NXP) created 
			  the first generations of audio processing chips that were specifically 
			  targeting real-time audio. In those days it was also not crazy-expensive
			  to create custom chips, so companies like Roland/Boss, Harmon 
			  (Digitech), Yamaha, and even Kutzweil created in-house processing chips 
			  to do specific tasks (like reverb). As the pedal market moved into the 
			  digital era, the following DSP platforms emerged:
			  **NXP** - They had the first 24 bit DSP chip that was fast enough to 
			  process audio. Earlier things from TI and ADI were only 16 bits, which 
			  was not enough. Line 6 (DL4) and Eventide (H9) are examples of NXP 
			  users.
			  **SHARC** - Super Harvard Architecture RISC Computing. One of the 
			  best names in the chip industry! Two different guys claim to have 
			  invented the name fought about it for years. It took so long to develop 
			  that our CEO called it a "money to ******** converter"! Nevertheless 
			  this 32 bit floating point chip had the right tools, the right 
			  architecture, and the right price to eventually take top spot in the 
			  audio DSP market. It's not only all over pedals (Strymon, Line 6) but 
			  also pro audio, car HiFi (BMW, Audi, Mercedes, etc.) and top Audio/Video
			  receivers (less so now).
			  **BlackFin** - There was a huge battle inside ADI from another group 
			  working on fixed point processors. The BlackFin team had the political 
			  upper hand for a while, but pushing a 16 bit fixed point DSP into audio 
			  applications was not a great idea. They eventually bombed the price so 
			  low that companies could run the chip in double precision and compete 
			  with SHARC. Empress and Fishman use BlackFin.
			  **SigmaDSP** - SHARC needs lots of power, its big, expensive and must
			  be programmed in C. It is also "general purpose" and used in things 
			  like the braking systems in high-speed trains. ADI recognized that a 
			  audio-specific DSP that could be programmed with a graphic editor could 
			  be small and really fast and efficient. Bob Adams (AES Fellow) was the 
			  creator of the chip and Jesse Remignanti was the leader of the software 
			  tools. Bob Chidlaw (former CSO at Kurzweil) consulted on creating 
			  algorithms for ADI and learned to program reverbs on SigmaDSP at the 
			  machine code level. All of them worked for me at ADI. A few years later 
			  when we were working on the 3rd generation and thinking about target 
			  markets, I thought "wow, this is perfect for effects pedals". With the 
			  blessing of the CEO, I started Source Audio with Jesse and Bob Chidlaw. 
			  Bob Adams was our advisor. Over the years, SigmaDSP chips got faster and
			  faster and supported more and more instructions. Things like the C4 
			  need 3500 instructions running per cycle, and SigmaDSP can do it. 
			  Because they are small and efficient, it's possible to put 2 in one 
			  pedal (Ventris and Collider). That is not practical with something like 
			  SHARC. ADI did not want to support small customers programing SigmaDSP 
			  at the assembly code level, so Source Audio is the only pedal company 
			  that has access to using these chips as we do. Pedal companies are 
			  small. Big semiconductor companies don't develop chips for us.
			  **SPIN FV-1** - I believe this was created as a reverb chip for 
			  karaoke machines. It has something like 120 instructions and 90dB (or 
			  less?) of SNR. It is not powerful and the audio performance (as [@moirearty](https://www.thegearpage.net/board/index.php?members/246516/)
			  points out above) is downright terrible. NO, there is nothing anyone 
			  can do with analog tricks to make that core be better than what it is. 
			  It is analog in and analog out. If you play Dolby-like NR tricks, you 
			  limit dynamic range. There is no free lunch. Despite these limitations, 
			  there are many pedal companies that have created successful products 
			  with the FV-1 (Neunaber, Chase Bliss, Caitlinbread, Walrus, and many 
			  others). There are 3 things to take from this. 1) The FV-1 architecture 
			  is very limited, but effective. 2) Some of the designers have been 
			  creative in using a very small set of DSP instructions (Neunaber is a 
			  great example of this). 3) Most pedal consumers are not picky about 
			  audio performance. If you have an FV-1 pedal and like it, you are not 
			  picky about audio performance. One other observation: In that thread 
			  about pedal companies not being clear about using digital processing? 
			  Some of the past offenders were using the FV-1. If you are an analog 
			  pedal designer and want to dip your toe into digital, the FV-1 could 
			  open that door. If you are a pedal company with the ability to create 
			  algorithms and program a DSP, you would not pick the FV-1. There would 
			  be no point.
			  **The future** - General purpose processors of the size and power to 
			  go into a pedal have not been fast enough historically to run real-time 
			  audio and replace Audio DSP chips. You could do it on a computer, but 
			  those processors need fans, heat sinks, etc. But, at some point....the 
			  audio DSP chip era will end. Over the last 5 years some 32 bit ARM-based
			  RISC chips have emerged that can get the job done. As noted by others, 
			  Strymon and UA have new pedals using 32 bit ARM chips. I believe that 
			  the H90 is also in this camp. What about Source Audio? The current 
			  generation of 32-bit ARM cores cannot match the dual DSP processing 
			  needed for Collider and Ventris. The current 32 bit ARM cores cannot run
			  the 3500 DSP instructions needed for the C4 synth. In other words, they
			  are not yet fast enough to suit our needs. HOWEVER, 64 bit ARM cores 
			  are now emerging and to us this seems like the sweet spot for ultra-high
			  performance digital pedals in the future
			- So, there you go. My current take on DSP, RISC, and pedals!!!! ![:)](data:image/gif;base64,R0lGODlhAQABAIAAAAAAAP///yH5BAEAAAAALAAAAAABAAEAAAIBRAA7)
	- Check out [Faust](https://faust.grame.fr/) as a language for audio embedded system design
-
-
- # Comments
	- |<div style="width:20px">ID</div>|<div style="width:90px">DSP</div>|<div style="width:150px">Pros</div>|<div style="width:80px">Cons</div>|<div style="width:80px">Other</div>|<div style="width:120px">Get</div>|
	  |--|--|--|--|--|--|
	  |1|Teensy|Use audio shield, Blackaddr audio (?), Faust |Blackaddr dead (?), Uses Arduino IDE Hobbyist, Real time (?)|-|?|
	  |2|STM|Check OWL Pedal|Not uses elsewhere (?)|Research|?|
	  |3|ESP32|Faust, Examples, ESP-ADF, Better than Teensy (?)|Not an actual DSP, Real time (?), No audio shield, Mainly used for Voice Recognition/AI stuff|-|?|
	  |4|ADI Sharc|Professional, Widely used, Examples|Expensive|-|N (Expensive)|
	  |5|FXCore|Successor to the FV-1, For audio effects|Assembly, Not examples|-|N (Assembly)|
	  |6|pi-Stomp Core|Pi|Pi|-|N|
	  |7|pedalshield Due|Arduino|Arduino|-|N|
	  |8|Electrosmith Daisy|-|-|Research|?|
	  |9|Spin FV-1|Established|Old, Assembly|-|N (Assembly)|
	  |10|FPGA|-|-|Research|N|
	- Definitely buying **Option 4** from **TI DSP**.
		- Nah probably **Option 3**.