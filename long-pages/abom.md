## Guide
- Get the executable by any means necessary.
- Place the executable in a folder either in ProgramData or Program Files, in its own folder called aBOM. Make note of this path.
- Edit your environment variables by searching "Edit environment variables for your account" in the start menu search, and clicking on the first result.
- Find the `Path` variable under either `User` or `System` and add the path of the folder containing the executable.
- To test if it was done correctly, you may open a terminal window and type the command `abom`, and you should be greeted with the welcome screen.
- The recommended way to use aBOM is through KiCAD, to set this up, first open the schematic editor. This can be the schematic in any project.
- Go to `File -> Export -> Netlist...` and click `Add Generator`, add the title `aBOM` and add the command `abom "%I" "%O".csv`. This automatically allows KiCAD to use the current schematic as input to aBOM. It also allows you to set the name of the output files.
- Clicking export netlist should then output the auto-generated BOM in the specified directory.
- ### Extra Notes,
- For the script to be able to automatically get manufacturer, order-codes, supplier, and price details, the schematic needs to have an MPN field. It must be listed as `MPN` all caps!

## KiCost Notes
- [KiCost](https://github.com/hildogjr/KiCost)
- [Installing](https://hildogjr.github.io/KiCost/docs/_build/singlehtml/index.html#document-installation)
- Can take BOM `.csv` files but by default the MPN doesn't get outputted in the BOM.
    - Need to write a custom script to output it to the BOM
- KiCAD Schematic editor doesn't natively export to `.xml` so need to use a workaround using `File -> Export -> Netlist -> Add Generator`.
    - Add an XML generator.
    - KiCAD automatically outputs the schematic as an XML.
    - By using the designator `"%I"` and any neutral executable command like `echo "%I"`, will output the `.xml` file to the project directory.
- Can add the generator to use KiCost as the command by using `kicost -i "%I" -w`.
    - `-i` is for the input.
    - `-w` is for overwriting existing outputs and can be omitted.

## Improvements
- Use the Legacy Bill of Materials Generator instead of the netlist generator.
- Implement [KiBoM](https://github.com/SchrodingersGat/KiBoM) for better KiCAD netlist reading.
- Clean up the code to have it ready for review.
- Add to the guide about the .config folder.
- Write in the guide that the terminal/KiCAD needs to be restarted if the user added abom to the path.
- Maybe make the config.yaml file be in the same directory as the .exe? Or just not need the config file?
- Mention bug were it might fail because of not being able to write/delete the temp or output files. Probably due to file path issues or other programs accessing the files. Need to have './' in the output file name for it to be outputed in the current directory.
- Add different flag options, (not use KiCost -s/--simple, specify ditributor -l/--distributor-list, download datasheets -d/--download-datasheets, add headers and extra info -h, --headers).
- General issues when running it through KiCAD.
- Added grouping by value, then by footprint, then by DNP.
    - Group by MPN so that the mixed valued MPN entries get separated.