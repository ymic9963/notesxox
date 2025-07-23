# Software Development
Page for indexing and describing anything soft-dev related.
- TODO.
	- Add phase shift in swavgen
	- Add 24-bit signed PCM data extraction to ADX.

## Notes Index
- [[DSP]]
- [[MSYS2, Cygwin and MinGW-w64]] - Info regarding these compilers/environments
- [[CMake]]
- [[Clang]]
- [[ninja]]
- [[Make]]
- [[Docker]]
- [[Hydra]] - Cool visuals
- [[sw-testing]]
- [[Hexadecimal]]
- [[git]]
- [[audio-prog]]
- [[ssh]]
- [[regex]]

## OS
- [[Windows]]
- [[Linux]]

## Projects
- [[edect]] = [[twc]]
- [[act]] = [[swavgen]], [[mix2mono]], [[adx]], [[dftt]]
- KiCAD Net Class Clearance Matrix

## Programming Processor Families
- [[Programming TI]]
- [[Programming ATmega]]

## WIPs

### aBOM
- Try and combine [KiBoM](https://github.com/SchrodingersGat/KiBoM) and [KiCost](https://github.com/hildogjr/KiCost)
    - Already figured out how to get the order codes in aBOM.
    - Try to use the BOM output capabilities of KiBoM while getting the prices with KiCost.
    - Have a simple output using KiBoM.
    - Might not be necessary to combine them because I'm not sure whether KiBoM's features are really that useful.

### hebodec
- Binary/Octal/Hex/Decimal converter, called dohb, or hedeboc
    - Allow optional prefix like 0b0101 or 0x1A.
    - Only have a single line output.
    - Can choose the byte size of the output.
    - Can choose MSB or LSB first.
    - Can choose to have spaces or no spaces between the numbers, e.g. 0000 0001 for every four or every 8.
    - Best way to use it would be dohb --hex 3A --dec
        - Check if each option has a value next to it.
        - Use left to right reading of the options.

### Other
- Logseq plugin that downloads webpages and saves them to PDF or just downloads them.
	- Remove everything in its data folder except the CSS files.
	- Use [wkhtmltopdf](https://wkhtmltopdf.org/) to convert from html to pdf?
	- [Typescript plugin exists!](https://github.com/GuiFerrari/html-pdf-node-ts) [or this one](https://github.com/vitorric/html2pdf)
- Demoscene, cracktos, warez scene
- Research Slow Scan TV.
- x32 debug and crackmes.
- Study Aphex Twin's sample brain.
- Understand Docker
- Create cool QR codes
- [[Server]]

### edect
- Via calculator
- Rez Value Helper, rezvh,
	- [Resistor colour code](https://www.digikey.co.uk/en/resources/conversion-calculators/conversion-calculator-resistor-color-code)
	- [SMD resistor code calculator](https://www.digikey.co.uk/en/resources/conversion-calculators/conversion-calculator-smd-resistor-code)
	- Find resistor divider resistor values
	- Parallel resistor values
	- Voltage divisor and parallel equivalent
	- Ratios

### Audio tools,
- Audio CLI Tools - ACT,
    - Can make a UI for it and call it ACTion or ACTUI.
- Audio player? splay, sound play, spr,
	- Play files given to it
	- Can play a list of files as input - either txt input or string input
	- Can play the files listed in a directory.
	- All from the terminal.
- Figure out something real time?
- Panning tool
	- Cool [SO answer](https://stackoverflow.com/questions/67062207/how-to-pan-audio-sample-data-naturally)
- Convolution tool
- Modulation tool, AM, FM, QPSK?
	- [What is AM](https://electricalworkbook.com/amplitude-modulation/)
	- [Geeksforgeeks](https://www.geeksforgeeks.org/amplitude-modulation-definition-types-expression/)
- Filter tool
- Find max peak of file in dB.
    - Or find LUFS, great article [here](https://www.izotope.com/en/learn/what-are-lufs).
    - Paper for measuring audio loudness by the ITU [here](https://www.itu.int/dms_pubrec/itu-r/rec/bs/R-REC-BS.1770-5-202311-I!!PDF-E.pdf).
    - [SO question](https://stackoverflow.com/questions/2445756/how-can-i-calculate-audio-db-level).
- DFT tool ([[dftt]])
	- Output fourier coeffs for a given file.
	- Implement FFT as well.
- fdca, From Data, Create Audio
	- Create audio files from data.
	- Can have any encoding in the WAV header since that just tells the player how to treat the file.
	- Have CSV input files, CSV input strings (like in dftt), and other files to be used as hex input.
	- Treat the data as bytes (uint8) so that you can create audio from pictures or videos
    - Like [file2video](https://github.com/karaketir16/file2video)
- Waveform image tool, wage?
	- [Competition](https://github.com/bbc/audiowaveform)
	- Create waveform images from a sound file.
	- Links,
		- [BMP](https://en.wikipedia.org/wiki/BMP_file_format)
		- [Simplest format](https://stackoverflow.com/questions/16636311/what-is-the-simplest-rgb-image-format)
		- [PPM Spec](https://people.computing.clemson.edu/~dhouse/courses/405/notes/ppm-files.pdf)
		- [Write a PPM file](https://rosettacode.org/wiki/Bitmap/Write_a_PPM_file#C)
		- [SO Answer](https://stackoverflow.com/a/47785639/14501587)
		- [BMP Structure Web Archive](https://web.archive.org/web/20080912171714/http://www.fortunecity.com/skyscraper/windows/364/bmpffrmt.html)
		- [MagickCore](https://imagemagick.org/script/magick-core.php)
- sflacgen? - [link](https://xiph.org/flac/documentation_format_overview.html)
- [[DSP Processors]]
- Root TV

## Code Editors
- [[nvim]]

## Language Notes
- [[C]]
- [[Python]]
- [[pwsh-notes]]

## Code Formatting
- [Uncrustify](https://github.com/uncrustify/uncrustify) for C/C++.
- [black](https://github.com/psf/black) for Python.
- [clang-format](https://clang.llvm.org/docs/ClangFormat.html) for C/C++
	- [Style Options](https://clang.llvm.org/docs/ClangFormatStyleOptions.html)
	- This looks better than uncrustify

## Linters
- [clang-tidy](https://clang.llvm.org/extra/clang-tidy/), for C/C++.

## Static Analysis Tools
- [Coverity Scan](https://scan.coverity.com/dashboard)
- [Cppcheck](https://cppcheck.sourceforge.io/)
- [Sonarqube](https://www.sonarsource.com/products/sonarqube/downloads/)
- [Free for Open Source Application Security Tools](https://owasp.org/www-community/Free_for_Open_Source_Application_Security_Tools)
- [Source Code Analysis Tools](https://owasp.org/www-community/Source_Code_Analysis_Tools)

## Testing
- C/C++,
	- [[Unity]]
	- [[CMock]]
	- [[CTest]]

## Coverage
- C/C++
    - [gcov](https://gcc.gnu.org/onlinedocs/gcc/Gcov.html) for `gcc`.
	- [llvm-cov](https://llvm.org/docs/CommandGuide/llvm-cov.html) for `clang`.

## Fuzzing?
- [OSS Fuzz](https://github.com/google/oss-fuzz)
- [Clusterfuzz](https://github.com/google/clusterfuzz)
- [ClusterfuzzLite](https://google.github.io/clusterfuzzlite/)

## Installers
- [NSIS](https://nsis.sourceforge.io/Main_Page)
- [Inno Setup](https://jrsoftware.org/isinfo.php)
- [WiX](https://wixtoolset.org/)
    - Probably the best one?
- [InstallBuilder](https://installbuilder.com/) (paid)
- Info
	- [How to create windows installer?](https://stackoverflow.com/questions/49624070/sql-updates-migrations-how-to-create-windows-installer/49632260#49632260)
	- [How do I avoid common design flaws in my WiX / MSI deployment solution?](https://stackoverflow.com/questions/45840086/how-do-i-avoid-common-design-flaws-in-my-wix-msi-deployment-solution/45840087#45840087)

## To Read + Links
- [Clay](https://github.com/nicbarker/clay) - GUI in C ?
- [PICList](http://www.piclist.com/techref/piclist/index.htm?url=www.)
    - PIC related stuff!
- [Awesome TUIs](https://github.com/rothgar/awesome-tuis) - list of Terminal User Interfaces
	- [tuibox](https://github.com/Cubified/tuibox) - Very simple library for a TUI
- [Address Sanitizers (ASAN)](https://clang.llvm.org/docs/AddressSanitizer.html)
- [Writing Programs with NCURSES](https://invisible-island.net/ncurses/ncurses-intro.html)
- [Open Worldwide Application Security Project (OWASP)](https://owasp.org/about/)
- [Semantic Versioning](https://semver.org/)
- [National Vulnerability Database](https://nvd.nist.gov/)
- [CSound](https://flossmanual.csound.com/introduction/preface)?
- Kconfig
    - [Kconfig lib repo](https://github.com/ulfalizer/Kconfiglib)
	- [Kconfig extensions](https://pypi.org/project/kconfiglib/#kconfig-extensions)
	- [Kconfig language](https://www.kernel.org/doc/html/latest/kbuild/kconfig-language.html)
- [Semantic Versioning](https://semver.org/)
- [[c++notes]]
- [OpenSCAD](https://github.com/openscad/openscad/)
- [CadQuery](https://github.com/CadQuery/cadquery)
- [Conan C/C++ package manager](https://conan.io/)
- [Code Browser](https://codebrowser.dev/)
  
[[music]]