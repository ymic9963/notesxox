# Audio Programming
	- Available libs to use are in [[audio-libs]]. It was decided to use `libsoundio` for a more recent version even tho `PortAudio` offers ASIO and simultaneous input/output stream. See differences [here](https://github.com/andrewrk/libsoundio/wiki/libsoundio-vs-PortAudio). The `libsndfile` libarary is used for more simple audio utilities. Everything will be open source!
- ## Ideas
	- Encrypt files using audio files, Encrypt an audio file using another audio file (modulation), Steganography, Pitch shifter, Slow down/speed up, Output Fourier Coefficients for a specific file,
	- Find the sound information for a file, e.g. >0db locations, high distortion...
- ## Notes
	- Under `programs/` there's the source for some interesting tools for converting, concating etc.
	- Under `examples/` there's also the examples to make sine waves, loop the file, etc.