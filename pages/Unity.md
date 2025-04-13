- From [ThrowTheSwitch.org](https://www.throwtheswitch.org/unity)
- Their [Decide-o-tron](https://www.throwtheswitch.org/decide-o-tron) helps I guess.
- Can use [simulators](https://www.throwtheswitch.org/build/cross) to make tests on the build targets.
- [(PDF) Unity Assertions](..\assets\UnityAssertionsCheatSheetSuitableforPrintingandPossiblyFraming.pdf)
-
- ## Using Ruby
	- Ceedling,
		- Uses Unity, CMock, Rake, CException to create a testing environment for C projects.
-
- ## Using Unity with Make
	- [Source](https://www.throwtheswitch.org/build/make)
	- Their tutorial is a bit strange and has some mistakes!
		- Send them fixes?
	- Made a `Makefile` that is for a project structure that looks like this,
	  ```
	  ├───build
	  ├───formatted
	  └───test
	      ├───build
	      ├───results
	      └───unity
	  ```
		- Where the root directory contains all source files, and all built objects for coverage and testing go into `test/build`.
		- (Project structure outputted using `tree .` command)