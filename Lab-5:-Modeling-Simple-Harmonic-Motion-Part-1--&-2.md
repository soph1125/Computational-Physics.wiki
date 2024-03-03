# Part 1: Overview
* In this lab we collected data for the position of a mass oscillating on a spring as a function of time.
* The general solution to describe the motion of a mass oscillating on a spring is: 𝑥(𝑡)=𝐴𝑐𝑜𝑠(𝜔𝑡−𝜙)
Our variables are:
x: Position of the mass in meters.
A: Amplitude, representing the height of the oscillation in meters.
ω: Angular frequency in rad/sec, indicating the net change of angle per unit of time.
ϕ: Phase constant in radians, determining the initial phase of the oscillation.
* Our procedure to to obtain position versus time data is as follows: we collected ring stand, spring, and weight, we added the weight to the end of the spring, and set up the Vernier device. After we set up the Vernier device, we ran the experiment and began the data collection process.

## Uploading the Data 
The following code is going to read in the data, and from there we extracted the data we needed. 
```python
from google.colab import files
uploaded = files.upload()
myimage = image.imread("Screenshot 2024-02-19 at 3.58.01 PM.png")
plt.imshow(myimage)
from google.colab import files

uploaded = files.upload()

for fn in uploaded.keys():
  print('User uploaded file "{name}" with length {length} bytes'.format(
      name=fn, length=len(uploaded[fn])))
# use astropy to read in your data file
from astropy.table import Table
data = Table.read("csv-export.csv")
```
* From here we saved the time and position variables as more conveniently named arrays, and to calculate the man position, we subtract the average from the position. 
```python
# Saving the time and position data as arrays
time = data["Data Set 3:Time(s)"]
position = data["Data Set 3:Position(m)"]

# Subtracting the mean of the position from the position
meanposition=position-np.mean(position)
print(meanposition)
```
## Visualize and Analyzing Our Data
* Our code and plot corresponding to position vs. time:
```python
plt.figure()
plt.subplot(2,1,1)
plt.plot(time, position, label='Values')
plt.ylabel('Position')
plt.title('Simple Harmonic Oscillator')

plt.subplot(2,1,2)
plt.plot(time, meanposition, label='Values')
plt.xlabel('Time')
plt.ylabel('Mean Position')
plt.grid()
```
![image](https://github.com/soph1125/Computational-Physics/assets/135039506/d236972c-849d-4831-b426-3e9ef2cc98a3)

* Determining parameters from the analytical solution are as follows: The amplitude A and period T are estimated from the plot. The angular frequency ω is calculated using the period. We then had to modify the code to plot both the experimental data and the analytical solution.
Our amplitude, period, and angular frequency are:
```python
# Values of period and amplitude estimated from the graph
A = 0.05 # amplitude in m
T = 1.5  # period in sec
# calculate omega
omega = (np.pi*2/T)
print(omega)
```
## Plotting the Data and Analytical Solution
* We wrote a function to calculate the position of the simple harmonic oscillator, which takes in A, omega, phi, t, and returns position. 
```python
def calculate_pos(A,omega,phi,t):
  position = A*np.cos(omega*t-phi)

  return position
``` 
From here we used our previous code to plot our data and the analytical solution; we also used our function in this section. 
```python
plt.figure()
plt.subplot(2,1,1)
plt.plot(time, meanposition, 'k.', label='Data')
T = 1.275
omega = 2*np.pi/T
analytical_solution = calculate_pos(A,omega,0.1,time)
plt.plot(time, analytical_solution, 'm-', label = 'Analytic Solution')
plt.xlabel('Time')
plt.ylabel('Mean Position')
plt.title('Data and Analytical Solution')
plt.legend()
```
![image](https://github.com/soph1125/Computational-Physics/assets/135039506/50477941-0522-4f4b-9069-c8872ce9b85b)

From our plot, we were able to calculate: the spring constant (k), the initial position (x0), and the initial velocity (vx0). 
```python
#Calculating k:
m = .1 
T = 1.275 
omega = 2*np.pi/T
spring_contstant = (omega**2) * m
print(spring_contstant)

# Calculating the initial position:
initial_position = meanposition[0]
print(initial_position)

#Calculating the initial velocity:
initial_velocity = (position[1] - position[0]) / (time[1] - time[0])
print(initial_velocity)
```
# Part 2: Simple Harmonic Motion With Euler Method 

## Calculating Our Acceleration
* We wrote a function "acceleration" that was going to use k (spring constant), m (mass), and dx (displacement from equilibrium) in order to calculate the acceleration using Hooke's Law. 
```python
def acceleration(k,m,dx):
  a = (-k/m) * dx
  return a
```
## Initializing Position and Velocity 
* We wrote a function "initialize" that is going to take in our initial position (x0), initial velocity (v0), total time (tmax), and time step (dt) to calculate the number of time steps. We created time, position and velocity arrays, and this function is going to return time, position, and velocity arrays. 
```python 
def initialize(x0,vx0,tmax,dt):

  nsteps = int(tmax/dt)
  time = np.zeros(nsteps)
  position = np.zeros(nsteps)
  velocity = np.zeros(nsteps)

  position[0] = x0
  velocity[0] = vx0

  return time, position, velocity
``` 
## Calculating Euler
* To calculate Euler, we created a function called "calculate" that was going to take in our time, position, velocity arrays, spring constant, mass, and time step. The function is going to calculate the position and velocity as a function of time using the Euler Method. This function "calculate" is going to return a time, position, and velocity array. 
```python
def calculate(time,position,velocity,k,m,dt):
  omega = np.sqrt(k/m)
  phi = 0.35
  for i in range(1,len(time)):
    position[i] = position[i-1] + velocity[i-1] *dt
    velocity[i] = velocity[i-1] + acceleration(k,m,position[i-1]) * dt
    time[i] = time[i-1] + dt
  return time, position, velocity
```
From here we also needed to calculate our position using our initial equation:
```python
def calculate_pos(A, omega, phi, time):
  position = A* np.cos(omega*time -phi)
  return position
```
## Main Program
* All of the constants, initial conditions, calling of functions, and code for the plot is as follows: 
```python
# define the values for the initial position and velocity
# Using the values determined from Part 1
x0 = 0.044
vx0 = -0.15
# Setting the amplitude, mass, and spring constant to the values from Part 1
A = 0.05
m = 0.1  # assuming mass is in kg
k = 2.42

# The period determined from Part 1
T = 1.275
# Setting the time step to a small fraction of the period
dt = T / 100

# Setting tmax to 5x the period
tmax = 5 * T

# Calling initialize
time, position, velocity = initialize(x0, vx0, tmax, dt)

# Calling calculate
time, pos, vel = calculate(time, position, velocity, k, m, dt)

# Plotting position versus time
plt.figure(figsize=(8,6))
plt.plot(time,pos, label = 'Position')
plt.title('Position vs. Time (Euler Method)')
omega = np.sqrt(k/m)
analytical_solution = calculate_pos(A,omega,-0.5,time)
plt.plot(time, analytical_solution, 'm-', label = 'Analytic Solution')
plt.xlabel('Time')
plt.ylabel('Position')
plt.legend()
```
![image](https://github.com/soph1125/Computational-Physics/assets/135039506/2c7028cf-6f0b-4a06-83dc-b06158535b8e)

## Conservation of Energy
* The total mechanical energy of a mass oscillating on a spring can be represented by: 𝐸=𝐾𝐸+𝑃𝐸 
* For a one-dimensional oscillator that is moving only in the x direction, the total energy is: 𝐸=1/2𝑚𝑣^2𝑥+1/2𝑘𝑥^2

Our plot of total energy vs. time for the Euler solution is as follows: 
```python 
total_energy = 0.5 * m * velocity ** 2 + 0.5 * k * (position) ** 2

plt.figure(figsize = (8,6))
plt.plot(time , total_energy , label = 'Total Energy')
plt.title('Total Energy vs. Time')
plt.xlabel('Time')
plt.ylabel('Total Energy')
plt.legend()
```
![image](https://github.com/soph1125/Computational-Physics/assets/135039506/52c2f0cc-42ef-4c0f-9403-f80a9e7d0635)

* The plot of total energy vs. time indicates that energy is not conserved in the Euler solution. The energy is fluctuating, which means that the Euler method is not the best approach to use with our data. 

## Euler-Cromer Solution 
* In this section we modified our function so that the 𝜔𝑖+1 is used to calculate 𝜃𝑖+1. 
The Euler-Cromer function:
```python
def euler_cromer_calculate(time,position,velocity, k,m,dt):

  for i in range (1,len(time)):
    time[i] = time[i-1] + dt
    velocity[i] = velocity[i-1] + acceleration(k,m,position[i-1]) * dt
    position[i] = position [i-1] + velocity[i] * dt

  return time, position, velocity
```
Calling the main function and the Euler-Cromer function: 
```python
ime_ec, position_ec, velocity_ec = initialize(x0,vx0,tmax,dt )
time_ec, position_ec, velocity_ec = euler_cromer_calculate(time_ec, position_ec, velocity_ec, k,m,dt)
```
* Our final plots consist of plotting position vs time using the Euler Cromer method, and plotting the total energy vs time using the Euler Cromer method. 
```python
plt.figure(figsize=(8, 6))
plt.plot(time_ec, position_ec, label='Euler-Cromer Position', color='purple')
omega = np.sqrt(k/m)
analytical_solution = calculate_pos(A,omega,-0.5,time)
plt.plot(time, analytical_solution, 'b-', label = 'Analytic Solution')
plt.title('Position vs. Time (Euler-Cromer)')
plt.xlabel('Time')
plt.ylabel('Position')
plt.legend()

# Plotting total energy versus time for Euler-Cromer
total_energy_ec = 0.5 * m * velocity_ec**2 + 0.5 * k * (position_ec)**2
plt.figure(figsize=(8, 6))
plt.plot(time_ec, total_energy_ec, label='Total Energy (Euler-Cromer)', color='pink')
plt.title('Total Energy vs. Time (Euler-Cromer)')
plt.xlabel('Time')
plt.ylabel('Total Energy')
plt.ylim(-1,1)
plt.legend()
plt.show()
```
![image](https://github.com/soph1125/Computational-Physics/assets/135039506/57669564-6ba6-4457-a11a-957a06846aaf)

* The main difference between the Euler and Euler-Cromer methods is how they update the position and velocity values in each time step. In the Euler method, the current velocity is used to calculate the next position, and this newly calculated position is then used to determine the next velocity. In the Euler-Cromer method, the current velocity is used to calculate the next position, but this updated position is then used to determine the next velocity.
* For this example, the Euler-Cromer solution tends to conserve energy better than the Euler method. Although in my graph it looks like the total energy is zero, however, it is just near zero; adjusting the y limits would represent this statement better. 