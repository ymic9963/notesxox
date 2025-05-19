- **Add**,
	- **Phase Shifting**
		- Can set the start and end of the generated wave depending on the phase shift.
			- Depending on how many samples are in a full period, delay the generated wave by a specific amount of samples.
				- This may work to find how many samples are in a $$2\pi$$ period,
				- Using sine in the sampling domain, $$\sin{\omega t} = \sin{2\pi f t} = \sin{2 \pi f n / f_{s}}$$.
				- Equate to $$2\pi$$, $$2 \pi f n / f_{s} = 2\pi$$,
				- Total samples $$n$$ in a $$2\pi$$ period are, $$n = f_{s}/f$$.
				- Use ratios then to calculate the amount of samples to shift the wave by.
		- Would need a get_phase_shift() (or get_start_end() ?) function that happens before setting the header data.
			- This would set the start, end, and total number of samples struct members
			- The total number of samples would be end - start.
		- Maybe would have to use memmove() ?
	- Optional PEAK chunk when generating float encoding data
		- [See here](https://code.google.com/archive/p/awesome-wav/wikis/WAVFormat.wiki)
		- [And here](https://web.archive.org/web/20081201144551/http://music.calarts.edu/~tre/PeakChunk.html)
- **Issues and Bugs**,
	- Check if 24bit implementation for signed and unsigned works. It seems like they might be the same because the signed bit is the MSB of the int32_t but I'm using the first 3 bytes.
	- Line 1292, add a reminder that only unsigned 8-bit is supported by the wave format.
	- Could adapt the program so that you can pass a function pointer to convert the value
		- Unsure how this would work since the conversion functions also have a different data type.
		- They would probably have to be re-written to accept void pointers and convert them internally.
		- This would reduce the code by a lot actually since you would need one encode_xxx function for all encodings.
		- Pointer arithmetic would be needed which should be encoded_samples + (size_of_data_type * n) or something similar.
		- Actually, how would it differentiate between signed and unsigned if done this way???
			- I guess you don't care because bits are bits? Yeah I guess you don't care because it's about the encoder and decoder and how they read the data.
			- The value zero in decimal for signed PCM would be zero, but for unsigned it would be half the max value.
			- Use adx to extract the data and see!!!!!!!!!!!!!!!
			- Making the encode functions type agnostic won't work because pointer arithmetic would have to be done  and the compiler needs to know the type.
-
- Simple wave.WAV file generator.
- Tool to generate different wave types in .wav files with no dependencies.
- Maybe should have used the Microsoft headers?
- DONE Add a `--notes` option to input things like C4 or C5 etc
- [Repo](https://github.com/ymich9963/swavgen)
- wValidBitsPerSample does nothing!
- Gave up on more formats, here's some links for the IMA ADPCM,
	- [MultimediaWiki](https://wiki.multimedia.cx/index.php/Microsoft_IMA_ADPCM)
	- [Microchip](https://ww1.microchip.com/downloads/en/AppNotes/00643b.pdf)
	- [TI](https://www.ti.com/lit/ml/slap122/slap122.pdf?ts=1734620136097&ref_url=https%253A%252F%252Fduckduckgo.com%252F)
	- [IMA](http://www.cs.columbia.edu/~hgs/audio/dvi/IMA_ADPCM.pdf)
	- [TI](https://www.ti.com/lit/an/slaa361a/slaa361a.pdf?ts=1735158776639&ref_url=https%253A%252F%252Fduckduckgo.com%252F)
- Music notes webpages,
	- [UNSW](https://newt.phys.unsw.edu.au/jw/notes.html)
	- [Lutherie Information](https://www.liutaiomottola.com/formulae/freqtab.htm)
- ## How
	- Creating the WAVE file chunks by following the first resource.
	- Simplified the chunk size by using typedefs to signify one, two, four, or eight bytes.
	- Reducing the output size of the format chunk when writing to file to minimise padding issues.
	- #### Channel Mappings
		- Done by ORing the different hex values found [here](https://learn.microsoft.com/en-us/previous-versions/windows/hardware/design/dn653308(v=vs.85)?redirectedfrom=MSDN).
		- Different channel amounts mean different mappings so must figure that out.
			- 2 channels and value of 513 (0x200 | 0x1) maps both channels to the left.
			- 4 channels and value of 51 (0x1 | 0x2 | 0x10 | 0x20) gives FL FR BL BR.
			- 1 channel and FR or FL pans it left or right.
		- |Location|Hex Code|Decimal Code|
		  |--|--|--|
		  |SPEAKER_FRONT_LEFT|0x1|1|
		  |SPEAKER_FRONT_RIGHT|0x2|2|
		  |SPEAKER_FRONT_CENTER|0x4|4|
		  |SPEAKER_LOW_FREQUENCY|0x8|8|
		  |SPEAKER_BACK_LEFT|0x10|16|
		  |SPEAKER_BACK_RIGHT|0x20|32|
		  |SPEAKER_FRONT_LEFT_OF_CENTER|0x40|64|
		  |SPEAKER_FRONT_RIGHT_OF_CENTER|0x80|128|
		  |SPEAKER_BACK_CENTER|0x100|256|
		  |SPEAKER_SIDE_LEFT|0x200|512|
		  |SPEAKER_SIDE_RIGHT|0x400|1024|
		  |SPEAKER_TOP_CENTER|0x800|2048|
		  |SPEAKER_TOP_FRONT_LEFT|0x1000|4096|
		  |SPEAKER_TOP_FRONT_CENTER|0x2000|8192|
		  |SPEAKER_TOP_FRONT_RIGHT|0x4000|16384|
		  |SPEAKER_TOP_BACK_LEFT|0x8000|32768|
		  |SPEAKER_TOP_BACK_CENTER|0x10000|65536|
		  |SPEAKER_TOP_BACK_RIGHT|0x20000|131072|
		  |SPEAKER_RESERVED|0x80000000|2147483648|
		- Only combinations of up to 1024 work with headphones. Unsure if they work with other systems.
			- Therefore a max channel mask of 2047 with 11 channels can be achieved.
			- Channel mask also does not affect the number of channels, but if using a channel mask of 2048 and over, the channels covered by the 2048+ channel masks will not be played (even though the data is there).
- ### How it works,
	- Get options.
	- Generate wave in type double.
	- Encode the wave in the chosen encoding.
	- The variable to store the encoded samples is void* type to make it type-agnostic.
	- It gets casted according to the encoding function chosen to the appropriate data type.
	- This makes it easily iterable within the function, without needing data type sizes or item count parameters.
	- Also makes the code easier to read.
	- Then because the data is all in the variable, it just gets bulk outputed using the already known data about the wave.
- ## Resources
	- [WAVE File format](https://www.mmsp.ece.mcgill.ca/Documents/AudioFormats/WAVE/WAVE.html)
	- [WaveFileGem](https://wavefilegem.com/how_wave_files_work.html)
	- [Multiple channel audio data and WAVE files](https://learn.microsoft.com/en-us/previous-versions/windows/hardware/design/dn653308(v=vs.85))
	- [Creating a sine wave with PCM](http://www.topherlee.com/software/pcm-tut-sine.html)
	- [ITU-T G.191](https://www.itu.int/itu-t/recommendations/rec.aspx?rec=G.191)
	- [ITU-T STL](https://github.com/openitu/STL/tree/dev)
	- [Companding on embedded systems](https://github.com/deftio/companders)
	- [Waveform Coding Techniques](https://www.cisco.com/c/en/us/support/docs/voice/h323/8123-waveform-coding.html)
	- [Mu-Law and A-Law Compression Tutorial](https://web.archive.org/web/20110719132013/http://hazelware.luggle.com/tutorials/mulawcompression.html)
	- [Basic Waveforms](https://thewolfsound.com/sine-saw-square-triangle-pulse-basic-waveforms-in-synthesis/)
	- [Additive Synthesis](https://pytorch.org/audio/stable/tutorials/additive_synthesis_tutorial.html)
	- [Sine Wave](https://en.wikipedia.org/wiki/Sine_wave)
	- [Square Wave](https://en.wikipedia.org/wiki/Square_wave)
	- [Triangle Wave](https://en.wikipedia.org/wiki/Triangle_wave)
	- [Saw Wave](https://en.wikipedia.org/wiki/Sawtooth_wave)