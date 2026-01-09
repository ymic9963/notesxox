# Current Return Path 
Notes on how current follows a path when returning back to the source.

Current follows the path of least impedance. Least resistance at low frequencies, and least inductance at high frequencies. It is important to note that it actually flows everywhere, and just that most of it will follow one path.

Even though the [[Current Loops]] can be shorter for the low freq. path, if the inductance is very high then high freq. current won't flow through the same path and will choose to return under the trace. Under the trace means that it will follow the same path as the trace but in the closest plane. This is due to conductors that carry the same current but in opposite directions, cancel each others' magnetic field, meaning the path with lowest impedance is the path directly under the trace. Also called mutual inductance between the traces.

In high frequencies, the supply to the ICs is the bulk capacitor and the current path travels back under the trace.

Having separate ground planes for analogue and digital sections of the board is common to make sure the return paths don't influence each other. However, separate planes doesn't mean completely separated, and it's best to have a star connection for both planes (connect in-between them). See [[Ground Loops]].

- [The Path of Least Impedance: How to Use Return Paths for Better PCB Design](https://www.allaboutcircuits.com/technical-articles/better-pcb-design-return-paths-impedance/) 
- [(PCB) Design Tip: Resistive vs. Inductive Return Current Paths](assets/design_tips.pdf)
- [Understand the AC and DC Return Path on a High-Performance Mixed-Signal PCB](https://resources.altium.com/p/understand-ac-and-dc-return-path-high-performance-mixed-signal-pcb)
- [How to Design Your PCB Return Current Path](https://www.nwengineeringllc.com/article/how-to-design-your-pcb-return-current-path.php)
- [What is the Electrical Return Path in a PCB?](https://resources.altium.com/p/what-return-current-path-pcb)
- [How to Handle Current Return Path for Better Signal Integrity](https://www.protoexpress.com/blog/current-return-path-signal-integrity/) - not as good as the other sources but validates the info.
- [(Video) When Electricity Doesn't Take the Shortest Path](https://www.youtube.com/watch?v=Fg86BXGWvJQ) 
