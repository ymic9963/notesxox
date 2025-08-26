# Open Source Licences
Notes on hardware and software (software section is WIP) licences. A great website that sums everything up is the [choosealicense.com/appendix/](https://choosealicense.com/appendix/).

## Open Hardware Licences (OHL)
### CERN OHL
- Released by CERN in 2020, and it is one of the newer licences. The [FAQ](https://gitlab.com/ohwr/project/cernohl/-/wikis/faq) has a lot of info worth reading. It aims to provide a solid legal basis for the sharing of hardware designs.
- Links,
    - [CERN OHL](https://cern-ohl.web.cern.ch/)
    - Homepage on [Open Hardware Repo](https://ohwr.org/project/cernohl/-/wikis/Documents/CERN-OHL-version-2)

#### Variants
- A strongly-reciprocal variant, CERN-OHL-S.
- A weakly-reciprocal variant, CERN-OHL-W.
- A permissive variant, CERN-OHL-P.
- Look at the user guides for how to use each variant and to license the work ([link](https://gitlab.com/ohwr/project/cernohl/-/wikis/Documents/CERN-OHL-version-2)).

#### General Info
- Software is **not** a component of the hardware design, therefore they recommend some FOSS licences,
	- [GPL3](https://www.gnu.org/licenses/gpl-3.0.en.html)-or-later if you want a strongly-reciprocal software licence.
	- [LGPL3](https://www.gnu.org/licenses/lgpl-3.0.html)-or-later or [MPL2](https://www.mozilla.org/en-US/MPL/2.0/) if you want a weakly-reciprocal software licence.
	- [Apache 2](https://www.apache.org/licenses/LICENSE-2.0) if you want a permissive licence.
- Can have a company logo on the board but recommended not to.

### TAPR OHL
- Tucson Amateur Packet Radio (TAPR) Open Hardware Licence (OHL).
- Released in 2007.
- [TAPR OHL](https://tapr.org/the-tapr-open-hardware-license/)
- Ship the documentation with the licence in a text file and declare it on the PCBs.

## General Licenses
### Creative Commons (CC) Licences
The [CC licences](https://creativecommons.org/share-your-work/cclicenses/) are applied to the documents of an OHL project. They are applied by entering a bit of text like,

"_© 2019. This work is openly licensed via [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)._"

Or by using the [CC licence Chooser](https://creativecommons.org/chooser/). Reminder that CC licences are **NOT** revocable.

## Certifications
### OSHW
The OSHW is a certification which identifies projects that follow the community definition of open source hardware (definition on [freedomdefined.org](https://freedomdefined.org/OSHW). The licences used for each part of the project (hardware, software, documentation) are selected in the application.

Notes on the [Certification Process](https://certification.oshwa.org/process.html) of the [OSHW](https://certification.oshwa.org/basics.html),
- Software must be licensed under any [OSI approved license](https://opensource.org/licenses).
- Documentation must be under a [CC Licence](https://creativecommons.org/share-your-work/cclicenses/) which depends on the project goals.
- Can also include branding, although this does not affect the license and is encouraged.
- To apply for a certification, one must complete the [application](https://application.oshwa.org/apply).
- After the application is completed, there are [Certification Mark Guidelines](https://github.com/oshwa/certification-mark/blob/master/README.md) to apply the OSH logo.

## Other links
- [Open Hardware Repository](https://ohwr.org/explore)
- [Open Source Hardware Association (OSHWA) Certification](https://certification.oshwa.org/)
- [More info](https://www.ladyada.net/library/openhardware/license.html)