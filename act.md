# Audio CLI Tools (ACT)
With a TUI/GUI called ACTion! Repos have been created.

Aims,
- Unix Philosophy ([link1](https://en.wikipedia.org/wiki/Unix_philosophy#Origin), [link2](https://www.linfo.org/unix_philosophy.html))
- POSIX compatible ([SO Question](https://stackoverflow.com/questions/48460942/how-and-when-should-i-use-posix-c-source-in-c-programs#48462901), [spec in Chapter 12](https://pubs.opengroup.org/onlinepubs/9799919799/), [Wikipedia](https://en.wikipedia.org/wiki/C_POSIX_library))

Todo,
- [ ] Clay will be the final GUI implementation
- [ ] Create IDFT tool
- [ ] Create waveform visualisation [[wage]]
- [ ] Create spectrogram
- [ ] Create audio player [[splayer]]
- [ ] Create from data create audio fdca [[fdca]]
- [ ] Create filter tool
- [ ] Create pitch shifter
- [ ] Create frequency modulation effect
- [ ] Create compressor
- [ ] Create limiter
- [ ] audet where you can do audet audio.wav --get-duration. This would help with using if statements when scripting or something. Doing audet audio.wav would just output all possible information about the file.

Maybe,
- [ ] [miniaudio](https://github.com/mackron/miniaudio) compatibility?

## v0.0.1
- [x] Create wave generation [[swavgen]]
- [x] Create mixing to mono [[mix2mono]]
- [x] Create extracting data from audio files [[adx]]
- [x] Create DFT tool [[dftt]]
- [ ] Create amplitude modulation effect
- [x] Create windowing [[windfcn]]
- [ ] Create convolution summary [[conv]]
- [ ] Create audio concatenation (auppend)
- [ ] Create mix tool (mix)
- [ ] Use Python for an initial proof of concept for using the programs together
- [ ] Create docs/ directory with an index for better documentation.
- [ ] Properly apply licenses.
- [ ] Uncrustify.
- [ ] Check all TODOs and note down any notes.
- [ ] Make sure -lm is used in the makefile for linux if math.h is used
- [ ] Make sure 24-bit signed PCM is supported in all programs
- [ ] Mention in ACT README that this project exists so I could teach myself how these things work. Mention how it tries to use the Unix philosophy for a minimalist and modular set of software tools
- [ ] Re-write to use getopt....see [(Video) How to Actually Learn C (2027 Edition)](https://youtu.be/GqEeOrDk5DI?si=OJtwbW-MLvxav34p)

## v0.0.2
- [ ] Create distortion effect
- [ ] Create reverse effect
- [ ] Audio trimmer - autrim
- [ ] Audio splitter - ausplit
- [ ] Create fadein/out tool, aufade
