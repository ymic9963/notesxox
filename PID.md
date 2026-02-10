# PID
**P**roportional-**I**ntegral-**D**erivative Controller 

([Source](https://en.wikipedia.org/wiki/Proportional%E2%80%93integral%E2%80%93derivative_controller))
## How does it work?
A setpoint ($SP$) is used so that it is the target sensed value. The currently sensed value is the process variable ($PV$), and the difference between $SP$ and $PV$ is the error ($e(t)$). For each Proportional, Integral, or Derivative term, the calculation with the error is multiplied by a gain of $K$, which is the constants that are applied on tuning of the PID controller. 

Essentially, the controller continuously calculates an error value as the difference between a desired setpoint $SP$ and a measured process variable $PV$ and applies a correction based on proportional, integral, and derivative terms.

- $P$ is proportional with $K_{p}$ to the current value of the $SP − PV$ error $e(t)$
- $I$ is for past values of the $SP − PV$ error and integrates them over time times constant $K_{i}$
- $D$ is a best estimate of the future trend of the $SP − PV$ error, based on its current rate of chang times $K_{d}$

Setting $P$ to be very high, will emulate ON-OFF or bang-bang control ([Source](https://x-engineer.org/on-off-control-system/)) 

The integral term is not from 0 to time $t$, it is from $t_{n}$ until $t_{n - 1}$ which means it is from the current sample time to the previous sample time. It then gets added up to the previous integral to find the entire integral up until the current sample time. The time to get each sample is discrete and not continuous so it would be a time intervals e.g. 1 second.

The $D$ term is usually negative since it is the rate of change of the error. Often an aggressive lowpass filter is added before the calculation to mitigate any noise from the readings since that can drastically affect the term.

### Control Function
The overral function of the PID is,
$$
 u(t) = K_{p} e(t) + K_{i} \int_{0}^{t} e(\tau)d\tau + K_{d} \frac{de(t)}{dt}
$$

### Standard Form
In the standard form of the above equation, $K_{i} = K_{p} / T_{i}$ and $K_{d} = K_{p}T{d}$. This so that the two replaced constants are time and therefore are more quintifiable. $T_{i}$ is the time the integral term contribution takes to equal the proportional contribution. Proof for that is below,
$$
    I = \frac{K_{p}}{T_{i}} \int_{0}^{t} e(\tau) d\tau = \frac{K_{p}}{T_{i}} e(t) t
    P = K_{p} e(t)
$$

when $I = P$

$$
K_{p} e(t) = \frac{K_{p}}{T_{i}} e(t) t
T_{i} = t
$$

## Examples
The PID controls the duty cycle used to power a heater (heater is an AC component but for the sake of the example it is simplified). Set an $SP$ of 65C for the heater and also limit the output duty cycle of the PID to 60% so that max power is not used. If $K_{p} = 20$ and a temperature of 20C is read as the $PV$, then the error $e(t) = SP - PV = 65 - 20 = 45C$ would then get multiplied by 20 so the P term would equal 900. In this case this 900 is the duty cycle, which would then get limited to 60. As temperature increases then the error would get smaller, e.g. a $PV$ of 63 would give an error of 2, which means that the duty cycle would drop to 40%. The I and D terms also play a role in this but for the sake of the example they are considered to be 0.

## Implementation
Usually implemented in software with multiple ways of writing it. There were hardware implementations as well. Sometimes only P or only I is good enough.

## Tuning
To tune the PID, you usually start with I = D = 0 and then start with a low P value. You then observe any obershoots or undershoots and adjust accordingly. The tests for this should be consistent and reliable. 

You can also use equations to find a rough first value to use, using the example above. if you want your heater to be power limited to 60% until 60C with an SP of 65C you would do,
$$
    P = K_{p} e(t)
    P / e(t) = K_{t}
    K_{t} = P / (SP -PV)
    K_{t} = 60 / (65 - 60) = 12
$$

for an $I$ approximation, using the Standard Form above and by approximating $T_{i} = \tau$ which is the 63% point of the curve, you can approximate $K_{i} = \frac{K_{p}}{ \tau } \times t_{sample}$ where sample time is the time between samples. Sample time is needed because you want to integrate over the area between the different sample points.

### Lambda or Internal Model Control (IMC) Tuning
To use this tuning method, first do a test that replicates the real life scenario. Find the dead time $t_{d}$ which is the time where no change happens after a change in the controller's output. Then you need to find the process gain $g_{p}$ which is the change of $PV$ divided by the change in controller output ($\Delta PV / \Delta CO$). To find $\tau$, find the point where the $PV$ value is at 63% and it is the time from the end of the dead time to that 63% value. The closed loop time constant is called $\lambda$ or $t_{cl}$, and should be set between one and three times the value of $\tau$. Three times for a very stable and slower control loop or a smaller value for a faster control loop.

Once all these values have been acquired, the process gain or $K_{p}$ is calculated by,
$$
K_{p} = \frac{ \tau }{g_{p} \times (\lambda + t_{d}}
$$
and the integral time ($T_{i}$) is equal to $\tau$, and the derivative time ($T_{d}$) is equal to 0. 

[(PDF) Lambda Tuning — the Universal Method for PID Controllers in Process Control](assets/lambda-tuning-universal-method-for-pid-controllers-in-process-control-en-42704.pdf)
[(PDF) Tuning Control Loops with the IMC Tuning Method](assets/an124_Tuning_Control_Loops_with_the_IMC_Tuning_Method.pdf)

### Ziegler-Nichols Tuning Method 
Start by finding the ultimate gain $K_{u}$ which is defined at the point where the system has stable and consistent oscillations. From this you then find the oscillation period $T_{u}$ which is the oscillation period. You then use the table below to find the appropriate terms.

([Wikipedia](https://en.wikipedia.org/wiki/Ziegler%E2%80%93Nichols_method))
([ControlGuru](https://controlguru.com/ziegler-nichols-tuning-poor-choice-for-production-processes/))

## Integral Windup
([Source](https://en.wikipedia.org/wiki/Proportional%E2%80%93integral%E2%80%93derivative_controller#Integral_windup))
Issues can happen if you constantly integrate from the start of your PID controller taking measurements. Your I value will be very high because I would take into account all previous error values. This is called integral windup, and there's some ways to fix it. One way is waiting on the P term to stabalise and then start changing the I term.

