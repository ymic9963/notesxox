# TI
Notes on TI processors.

## Programming TI
Notes for programming TI family chips. Mainly C2000 right now.

### IDE
For the IDE it is **Code Compose Studio** (CCS) 12 ([link](https://www.ti.com/tool/download/CCSTUDIO/12.8.1), newest is 12.8.1). Newer VSCode-based versions like CCS Theia exist but the Eclipse-based older ones are better. 

Newer non-version 12 versions of the IDE also can a `.syscfg` file which I don't really understand how to use.

### Libraries
For C2000 processors the C2000ware SDK must be downloaded ([link](https://www.ti.com/tool/download/C2000WARE)). If locked it can be downloaded by CCS when importing an example project through Resource Explorer.

### Examples
Examples are in `C:\ti\C2000Ware_VERSION\device_support` and are imported via `File -> Import`.

### ICSP
For ICSP, common to use [JTAG](https://en.wikipedia.org/wiki/JTAG), example JTAG connection is shown below,

![jtag-example-ti.png](assets/jtag-example-ti.png)

![jtag-prog-example.png](assets/jtag-prog-example.png)

This depends on the processor so check the datasheets.

