# Control Systems
- **System** means it has inputs which get processed and are given as outputs.
	- If there is a direct relationship between the inputs and outputs then the system is **causal**.
	- The processing of the inputs is done by a **transfer function (H)**, which also describes the relationship of the inputs to the outputs.
- Two types,
	- **Continuous Time (CT)** with x(t) and y(t).
	- **Discrete Time (DT)** with x[n] and y[n].
- Different configurations,
	- Series connected system,
		- Has the inputs going to one transfer function, then the outputs of that to another transfer function, etc.
			- Output is H1 * H2.
	- Parallel connected system,
		- Each subsystem receives the same input and the outputs of those systems are summed into a single output.
			- Output is H1 + H2.
- Types,
	- Closed-loop feedback system,
		- Has a feedback loop where the output feeds back to the input.
			- Usually used to help stabilise the system.
		- If the feedback reduces the input value, it is called **negative feedback**, if it adds to the input value it is called **positive feedback**.
		- A common use case is where the error gets calculated at the summing point and inputted into the main transfer function.
		- Different types of [feedback systems](https://www.electronics-tutorials.ws/systems/feedback-systems.html).
		- Feedback transfer function is usually called $\beta$ with $\beta A$ being the loop gain.
	- Open-loop system.
		- No feedback, output does not influence input.
		- Can have feed forward control (or predictive control) which help the system react before an error actually occurs.
- Equations (used in [[Operational Amplifiers]] ),
	- Open loop voltage gain, $A_{ol} = \frac{V_{o}}{V_{i}}$.
	- Loop gain $\beta A$.
	- Closed loop voltage gain, $A_{fb} = \frac{A_{ol}}{1 + \beta A_{ol}}$.
		- Due to $A_{ol}$ usually being very high, the closed loop gain can be approximated by $A_{fb} = 1/\beta$.
	- Values usually specified in decibels [dB] by $20 log(x)$.
	- When $\beta = 1$ it is called unity feedback.
	- When $A = 1$ it is called unity gain.
- Sources,
	- [ElectronicsTutorials](https://www.electronics-tutorials.ws/systems/electronic-system.html)

[(PDF) UCD3138 Digital Controller Control Theory](assets/1727.UCD3138 Control Theory.pdf)

## Bode Plots
- A pole decreases signal phase by $90 \degree$ and changes the gain slope by $-20 dB/Dec$.
- A zero increases signal phase by $90 \degree$ and changes the gain slope by $+20 dB/Dec$.
- If the phase of the signal is decreased by $-180 \degree$, a negative feedback loop can turn into a positive feedback loop and oscillate.
- For a stable design, aim for a phase margin of more than $45 \degree$.
