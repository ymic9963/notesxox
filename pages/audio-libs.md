# Audio Libraries
- Starting [resource](https://audiodev.blog/newbie-resources/)
- ## Libraries
  | [JUCE](https://github.com/juce-framework/JUCE) | [PortAudio](https://github.com/PortAudio/portaudio) | [libsoundio](https://github.com/andrewrk/libsoundio) | [libsndfile](https://github.com/libsndfile/libsndfile) |
  | ---------------------------------------------- | --------------------------------------------------- | ---------------------------------------------------- | ------------------------------------------------------ |
  | [SDL](https://github.com/libsdl-org/SDL)       | [OpenAL Soft](https://github.com/kcat/openal-soft)  | [RtAudio](https://github.com/thestk/rtaudio)         |                                                        |
- ## JUCE
	- Open-source cross-platform C++ application framework.
	- From [website](https://juce.com/),
	    *- [...] used to  create standalone software on Windows, macOS, Linux, iOS and Android, as well as VST, VST3, AU, AUv3, AAX and LV2 plug-ins. […]*
	- Used for all types of applications in all platforms using the provided [templates](https://docs.juce.com/master/tutorial_choosing_projucer_template.html).
	- Has GUI capabilities.
	- **Projucer**
		- JUCE's own project configuration tool.
		- Can use CMake.
	- Heavy/Bloated?
- ## PortAudio
	- [Website](https://www.portaudio.com/)
		- *PortAudio is a free, cross-platform, open-source, audio I/O library. It lets you write simple audio programs in 'C' or C++ that will compile and run on many platforms including Windows, Macintosh OS X, and Unix (OSS/ALSA). It is intended to promote the exchange of audio software between developers on different platforms. Many [applications](https://www.portaudio.com/apps.html) use PortAudio for Audio I/O.*
	- [Docs](https://www.portaudio.com/docs/)
	- Open-source C/C++ library.
	- Used by [samplebrain](https://github.com/aeiouaeiouaeiouaeiouaeiouaeiou/samplebrain).
	- Suitable only for standalone apps and cannot do plugins.
	- **ACTIVE** but newest release was 2021...
- ## libsoundio
	- [Website](http://libsound.io/)
		- *libsoundio is a lightweight abstraction over various sound drivers. It provides a well-documented API that operates consistently regardless of the sound driver it connects to. It performs no buffering or processing on your behalf; instead exposing the raw power of the underlying backend. [...] appropriate for games, music players, digital audio workstations, and various utilities.*
	- [Docs](http://libsound.io/doc-2.0.0/index.html)
	- Open-source C library
	- Last commit was a year ago? Release April 2024
	- Cons:
		- Does not support ASIO, states that WASAPI is a suitable replacement?
		- Does not support having an input/output simultaneous stream.
	- PortAudio has both of the above features...
	- .vs [PortAudio](https://github.com/andrewrk/libsoundio/wiki/libsoundio-vs-PortAudio)
- ## libsndfile
	- [Web](http://libsndfile.github.io/libsndfile/)
		- *Open-source C library for reading and writing files containing sampled sound.*
	- [Docs](http://libsndfile.github.io/libsndfile/api.html)
	- Useful for smaller audio tools
- ## SDL
	- Simple DirectMedia Layer ([web](https://www.libsdl.org/))
		- *cross-platform development library designed to provide low level access to audio, keyboard, mouse, joystick, and graphics hardware via OpenGL and Direct3D.*
		- Does more than just audio.
		- Open-source, written in C, works natively with C++.
- ## OpenAL Soft
	- ???
- ## RtAudio
	- [Website](http://www.music.mcgill.ca/~gary/rtaudio/)
		- *[...] set of C++ classes that provide a common API (Application Programming interface) for realtime audio input/output across Linux, Macintosh OS-X and Windows operating systems. [RtAudio](http://www.music.mcgill.ca/~gary/rtaudio/classRtAudio.html) significantly simplifies the process of interacting with computer audio hardware [...]*