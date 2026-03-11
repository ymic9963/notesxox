# Simulink
Notes on Simulink

## Code Generation
- Ensure the target is set correctly and the UART for external mode is used correctly.
- Use subsystems and busses to keep everything organised and nice.
- System Initialize block allows you to set registers on startup.
- Initialise function executes on the start of the model.
- Can specify execution order for subsystems such as First or Last.
- Subsystems must be set as atomic units so that they can be generated as code. If not set then they are treated as an organisational thing.
- Use Embedded Coder to see the code for the blocks. Can also open the generated project in CCS.
- If bugs in blocks exist then you need to create modified .tlc files from the ones in the toolbox directory, and add these to the Matlab path, and the model custom templates.
- Set the sample time in the solver in model settings.
- Can set information overlays in the Debug tab such as signal dimensions, Base Data Types, Colors.
- Use a Switch Case block with a Switch Case Action Subsystem to make things more sequential and in some cases faster.
