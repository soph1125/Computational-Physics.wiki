# Background
1. Define what an ordinary differential equation is:
- An ordinary differential equation (ODE) is a differential equation that is dependent on only a single independent variable. 

2. Describe what a Taylor Expansion is and why it is useful:
- A Taylor Series approximates a function as a series of polynomials. 

3. Describe the general form of the Euler Method and why this is useful for approximating a solution to a differential equation:
- The general form of the Euler Method is a numerical technique that we use to approximate the solutions to ODE's. 

# This Lab
1. Describe how we apply the Euler method to approximate how the number of Uranium atoms declines as a function of time:
- We used the Euler method to approximate the decline in the number of Uranium atoms over time. We used the differential equation: 
dN/dt = -N/t. N represents the number of nuclei, t is time, and t (tau) is the half life of the nuclei. 

2. Note that in this particular example, we can solve the equation analytically. Nonetheless, this provides a nice way to introduce the Euler method and examine how some of our numerical choices affect the accuracy of our results.
-Although we used the analytical solution, the use of the Euler method was used to compare our results between the two. It demonstrated the difference between using different numerical computational techniques and how it is reflected in our results. 

3. Describe does the time step in the Euler method affects the accuracy of your results. Include the graph that illustrates how the time step affects the accuracy of your results.
- The time step that was used (dt) in the Euler Method influences the affects of the accuracy of the results. The smaller the timestep, the more accurate the solution will be. 
Attached below is the graph: 
![image](https://github.com/soph1125/Computational-Physics/assets/135039506/ed92f433-4271-4d7f-9783-35f6d992a77b)

# Lecture Air Resistance 
1. Describe the Euler method and why it is useful
- The Euler method models systems by using one or multiple differential equations. 

2. Describe how more complicated forces can be modeled
- The Euler method can model forces by using differential equations that incorporate the required forces. In this lecture, we used velocity, time, acceleration, and other variables; all of which were included in the differential equation and used to solve our problem. 

3. Describe how the accuracy of the results varies with the timestep
- The choice of timestep influences the accuracy of the numerical results. 
- Smaller timesteps are more accurate but increase the amount of time needed to calculate. 
- Larger timesteps are less accurate but decrease the amount of time needed to calculate. 

4. How do you know what timestep to use?
- The choice of timestep was chosen by considering the timescale, in this case, is was 200 seconds for the cyclist, so we wanted to use a small timestep for fast-changing systems. 
