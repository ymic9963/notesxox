# Linux Audio
Notes on Linux for audio.

All Linux distributions have the Advanced Linux Sound Architecture ([ALSA][]) which provides kernel driven sound card drivers. It replaces the original Open Sound System (OSS).  

There are two main sound servers for Linux. First one is called the JACK Audio Connection Kit (or [JACK][]; a recursive acronym) which is a professional sound server daemon that provides real-time, low-latency connections for both audio and MIDI data between applications that implement its API.

The second one is [PulseAudio][], which also does the same thing as JACK but is considered simpler to use and therefore used by most apps. JACK is apparently mostly used by pro audio applications.

The [PipeWire][] sound server was born because of their different applications. They could not be used at the same time when e.g. listening to music and making music. PipeWire is compatible with both and it is now the recommended sound server to use with Linux.

Also if audio interface is USB-compliant then it should just work!

## DAW
DAW options for Linux

### Ardour
- Open source
- Requires X11
- One time payment or subscription

### Reaper
- Free trial that always works but can buy
- [ReaScript](https://www.reaper.fm/sdk/reascript/reascript.php) in Lua

### FL Studio
Can use Wine or Bottles for using Windows software on Linux. See [FL Studio Linux Setup Guide](https://github.com/Torbuntu/fl-studio-linux-setup).

- [On Lutris](https://lutris.net/games/fl-studio/)
- [On Bottles](https://flathub.org/apps/com.usebottles.bottles)
- [On Wine](https://appdb.winehq.org/objectManager.php?sClass=application&iId=178)

## Links
- [LinuxMusicians](https://linuxmusicians.com/index.php)
- [LinuxAudio.org](https://wiki.linuxaudio.org/wiki/start)
    - [System configuration](https://wiki.linuxaudio.org/wiki/system_configuration)
    - [Music-making distros](https://wiki.linuxaudio.org/wiki/distributions)
- [ArchProAudio](https://github.com/chmaha/ArchProAudio) repo (download the README)
- [Arch Wiki Professional Audio](https://wiki.archlinux.org/title/Professional_audio)
- [Linux as a Pro Audio Workstation in 2025](https://gearspace.com/threads/linux-as-a-pro-audio-workstation-in-2025-the-complete-no-nonsense-guide.1458002/)
- [(Reddit) alsa vs pulseaudio vs jack vs pipewire ](https://www.reddit.com/r/linuxaudio/comments/1jkvwb6/alsa_vs_pulseaudio_vs_jack_vs_pipewire/)

[ALSA]: https://wiki.archlinux.org/title/Advanced_Linux_Sound_Architecture
[JACK]: https://wiki.archlinux.org/title/JACK_Audio_Connection_Kit
[Comparison of JACK implementations]: https://wiki.archlinux.org/title/JACK_Audio_Connection_Kit#Comparison_of_JACK_implementations
[PulseAudio]: https://wiki.archlinux.org/title/PulseAudio
[PipeWire]: https://wiki.archlinux.org/title/PipeWire
