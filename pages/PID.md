- **P**roportional-**I**ntegral-**D**erivative Controller
- ## How does it work?
	- Continuously calculates an error value as the difference between a desired setpoint SP and a measured process variable PV and applies a correction based on proportional, integral, and derivative terms.
	- Calculates the error e(t),
		- P  :: proportional to the current value of the SP − PV error e(t)
		- I   :: accounts for past values of the SP − PV error and integrates them over time to produce the I term
		- D :: a best estimate of the future trend of the SP − PV error, based on its current rate of change
		- ![{\displaystyle e(t)}](https://wikimedia.org/api/rest_v1/media/math/render/svg/98cb518a61ada87bcd636f531d4d9fd2e67876c3).
- ![PID_en.svg.png](../assets/PID_en.svg_1715521654799_0.png)
-
-
-
- ## Examples
- PID controls the temperature and is also connected to a temperature sensor so that it can change the temperature as it reads the current temperature.
- The sensed position is the [process variable](https://en.wikipedia.org/wiki/Process_variable) (PV).
- The desired position is called the setpoint (SP).
- The difference between the PV and SP is the error (e), which quantifies whether the arm is too low or too high and by how much.
- The input to the process (the [electric current](https://en.wikipedia.org/wiki/Electric_current)
  in the motor) is the output from the PID controller. It is called 
  either the manipulated variable (MV) or the control variable (CV).
  
  By measuring the position (PV), and subtracting it from the setpoint 
  (SP), the error (e) is found, and from it the controller calculates how 
  much electric current to supply to the motor (MV).