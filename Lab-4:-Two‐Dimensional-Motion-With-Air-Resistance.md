# Overview 
* In this lab we used the Euler Method to model systems that are changing with time. If we can determine how the system we are studying changes with time, then we can determine how the system will change by using tiny intervals of time. 

## Projectile Motion 
* This lab aimed to apply the Euler Method to a 2D projectile motion system with air resistance. 
* In this example, we had to keep track of both the position and velocity versus time in both the x and y directions.  
```python 
#Our parameters:
m = 10 
r = .2 
g = 9.8 
#Initial Conditions 
theta0_deg = 30 # degrees
theta0 = np.radians(theta0_deg)
y0 = 0.1
x0 = 0
v0=100
# Determine the initial x and y velocities
v0x = v0*np.cos(theta0)
v0y = v0*np.sin(theta0)

# The time step (dt)
dt = .1
```
* To Incorporate Air Resistance
``` python
#We used the coefficient of air resistance B2 by: 
C = 0.5
rho = 1.225
A = np.pi*r**2
B2 = C*rho*A
print('B2 = ',B2)
``` 

## Calculate Function 
* This function is going to take in velocity, mass, and B2, calculate the air resistance, and return the vertical acceleration
```python 

# write your function to calculate the vertical acceleration
# make air resistance an optional argument
def accely(v,m,b2=0):
  g = 9.8
  direction_v = v/np.abs(v)
  if direction_v is np.nan:
      a = -g
  else:
      a = -g - b2/m*v**2*direction_v

  return a
``` 
* This was repeated for horizontal acceleration
```python
def accelx(v,m, b2=0):
  direction_v = v/np.abs(v)
  if direction_v is np.nan:
      a = 0
  else:
      a = - b2/m*v**2*direction_v
  return a
```
* Our estimate of tmax was not going to work well in this example because of the influence of air resistance. 
* We need to stop the calculation when the height becomes <= 0. So we create a loop to stop the calculation once y is <= 0. 
This function will compute the Euler solution for position and velocity. 
```python
def calculate(x0,y0,v0x,v0y,m,b2,dt):
  x = [x0]
  y = [y0]
  vx = [v0x]
  vy = [v0y]
  time = [0]

  #The Euler calculation
  i = 1
  while y[i-1] >= 0:
    x.append(x[i-1] + vx[i-1]*dt)
    y.append(y[i-1] + vy[i-1]*dt)
    vx.append(vx[i-1] + accelx(vx[i-1],m,b2=b2)*dt)
    vy.append(vy[i-1] + accely(vy[i-1],m,b2=b2)*dt)
    time.append(time[i-1]+ dt)
    i += 1
  return time, x,y,vx,vy
```
* Now we must call the function to run our calculations and plot our results:
```python
#Calling our function
time, x,y,vx,vy = calculate(x0,y0,v0x,v0y,m,B2,dt)
#Plotting our results
plt.figure(figsize=(10,10))
yaxes = [x,y,vx,vy]
ylabels = ['x','y','vx','vy']
for i in range(len(yaxes)):
  plt.subplot(2,2,i+1)
  plt.plot(time,yaxes[i],'bo')
  plt.xlabel('Time (sec)',fontsize=20)
  plt.ylabel(ylabels[i],fontsize=20)
```
![image](https://github.com/soph1125/Computational-Physics/assets/135039506/a651b563-0216-4f18-bfa4-c225eed9fca6)

## Changing the Range 
* In this section we made a loop to run through the different values of theta to see how the range varies compared to the initial angle of the projectile. 
* We then compared the range values with and without air resistance. 
Without Air Resistance:
```python
# The mass, and radius of cannonball
m = 10 
r = .2 
# enter acceleration
g = 9.8
# enter initial conditions
theta0_deg = 30 # degrees
theta0 = np.radians(theta0_deg)
y0 = 0.1
x0 = 0
v0=100
# The timestep (dt)
dt = .2

ylabels = ['x','y','vx','vy']
plt.figure(figsize=(8,6))
# create an array of theta values
theta0_deg = np.arange(15,90,15)
for theta in np.radians(theta0_deg):
  y0 = 0.1
  x0 = 0
  v0=100
  # determine the initial x and y velocities
  v0x = v0*np.cos(theta)
  v0y = v0*np.sin(theta)

  time, x,y,vx,vy = calculate(x0,y0,v0x,v0y,m,B2,dt)
  plt.plot(x,y,label=f"theta = {np.degrees(theta):.1f}")
plt.xlabel('horizontal position (m)',fontsize=16)
plt.ylabel('vertical position (m)',fontsize=16)
plt.legend()
plt.title("Without Air Resistance",fontsize=20)
```
![image](https://github.com/soph1125/Computational-Physics/assets/135039506/7aeb0fcc-d704-480f-8be5-f1acc847183d)

With Air Resistance
```python
m = 10 
r = .2
g = 9.8

# Initial conditions
theta0_deg = 30 # degrees
theta0 = np.radians(theta0_deg)
y0 = 0.1
x0 = 0
v0=100

# Time step (dt)
dt = .2

ylabels = ['x','y','vx','vy']
plt.figure(figsize=(8,6))
# create an array of theta values
theta0_deg = np.arange(15,90,15)
for theta in np.radians(theta0_deg):
  y0 = 0.1
  x0 = 0
  v0=100
  # determine the initial x and y velocities
  v0x = v0*np.cos(theta)
  v0y = v0*np.sin(theta)

  time, x,y,vx,vy = calculate(x0,y0,v0x,v0y,m,0,dt)
  plt.plot(x,y,label=f"theta = {np.degrees(theta):.1f}")
plt.xlabel('horizontal position (m)',fontsize=16)
plt.ylabel('vertical position (m)',fontsize=16)
plt.legend()
plt.title("Without Air Resistance",fontsize=20)
```
![image](https://github.com/soph1125/Computational-Physics/assets/135039506/c297c4d3-05e6-45de-bd01-f5d44a6c5b69)

## Summary
* The range is larger without air resistance and smaller when air resistance is applied. This aligns with expectations, because air resistance slows down projectiles, reducing its range compared to the case where only gravity is present. Additionally, the angle at which the projectile is launched influences the range, and based on our graphs, we can see that 30 degrees produces the largest range. 