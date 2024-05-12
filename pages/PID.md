- **P**roportional-**I**ntegral-**D**erivative Controller
- ## How does it work?
	- continuously calculates an error value as the difference between a desired setpoint SP and a measured [process variable](https://en.wikipedia.org/wiki/Process_variable) 
	    
	      
	        
	          
	            PV
	          
	          =
	          y
	          (
	          t
	          )
	        
	      
	      
	    
	  ![{\displaystyle {\text{PV}}=y(t)}](https://wikimedia.org/api/rest_v1/media/math/render/svg/6b3000629ca91420af731ffaf74721b595d4cc39): 
	    
	      
	        
	          e
	          (
	          t
	          )
	          =
	          r
	          (
	          t
	          )
	          −
	          y
	          (
	          t
	          )
	        
	      
	      
	    
	  ![{\displaystyle e(t)=r(t)-y(t)}](https://wikimedia.org/api/rest_v1/media/math/render/svg/801274e6424890bbd73a54c0350a75f66bda967d), and applies a correction based on [proportional](https://en.wikipedia.org/wiki/Proportional_control), [integral](https://en.wikipedia.org/wiki/Integral), and [derivative](https://en.wikipedia.org/wiki/Derivative) terms
	- Calculates the error e(t),
		- P  :: proportional to the current value of the SP − PV error e(t)
		- I   :: accounts for past values of the SP − PV error and integrates them over time to produce the I term
		- D :: a best estimate of the future trend of the SP − PV error, based on its current rate of change
		- ![{\displaystyle e(t)}](https://wikimedia.org/api/rest_v1/media/math/render/svg/98cb518a61ada87bcd636f531d4d9fd2e67876c3).
- ![PID_en.svg.png](../assets/PID_en.svg_1715521654799_0.png)
-
-
-
-