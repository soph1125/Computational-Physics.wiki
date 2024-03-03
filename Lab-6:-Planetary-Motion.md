# Overview 
* The goal of this lab is to model the motion of a planet orbiting a star. We will start by modeling the Earth's motion around the Sun, but we write the code in such a way that it can be easily adapted to model other 2-body systems.
* Our distances will be in Astronomical Units (AU, where 1 AU is the mean distance between the Earth and the Sun), and our time will be measured in years.
* In this lab we assumed that the Sun is fixed at a central position, and the Earth revolves around it.

## Function For Program 
* The initialize function is going to take in initial x position (x0), initial y position (y0) initial x velocity (v0x), initial y velocity (v0y), total time (tmax), and time step (dt)
* The function is going to calculate the number of time steps, and is going to return the arrays in the following order: time, x-position, y-position, x-velocity, and y-velocity. 
```python
def initialize(x0,y0,v0x,v0y,tmax,dt):
  nsteps=int(tmax/dt)
  time = np.zeros(nsteps)
  x = np.zeros(nsteps)
  y = np.zeros(nsteps)
  vx = np.zeros(nsteps)
  vy = np.zeros(nsteps)
  x[0] = x0
  y[0] = y0
  vx[0] = v0x
  vy[0] = v0y

  return time,x,y,vx,vy
```
* The distance function is going to calculate the distance between the Earth and Sun given the Earth's x and y positions. We are going to assume throughout the the sun is located at coordinates x=0 and y=0, and that the Sun does not move. 
* Our distance function is going to take in the x-position (x), and y-position (y)
* The function is going to calculate the distance between the Earth and the Sun, and will return the distance r. 
```python
def distance(x0,y0):
  r=np.sqrt(x0**2 + y0**2)
  return r
```

* The calculate function is going to take in the time array (time), x-position (x), y-position (y), x-velocity (vx), y-velocity (vy), time step (dt) and the default value of cromer=True. 
* This function is going to calculate vx,vy, and time. If cromer=True, then the function will use the Euler-Cromer method to calculate x and y; if cromer=False, then the function will use the Euler method to calculate x and y. 
* The function will return the arrays in the order of: time, x-position, y-position, x-velocity, and y-velocity. 
```python
def calculate(time,x,y,vx,vy,dt, cromer=True):
  for i in range(1,len(time)):
    time[i] = time[i-1] + dt
    r = distance(x[i-1],y[i-1])
    ax = -4*np.pi**2 / r**3 *x[i-1]
    ay = -4*np.pi**2 / r**3 *y[i-1]

    vx[i] = vx[i-1] + ax * dt
    vy[i] = vy[i-1] + ay * dt

    if cromer==True:
      x[i] = x[i-1] + vx[i] * dt
      y[i] = y[i-1] + vy[i] * dt
    else:
      x[i] = x[i-1] + vx[i-1] * dt
      y[i] = y[i-1] + vy[i-1] * dt


  return time,x,y,vx,vy
```
* The function to make the plots is going to take in the time array (time), x-position (x), y-position (y), x-velocity (vx), and y-velocity (vy).
* The function will create a plot with one row and three columns. The first panel will plot y vs x, the second will plot x,y, and the radius vs. time, and the third will plot vx,vy, and the magnitude of the total velocity vs. time in the third plot. 
* Our function is not going to return anything because we will be calling it shortly. 
```python
def make_plots(time,x,y,vx,vy):
  plt.figure(figsize=(15,4))
  plt.subplots_adjust(wspace=.35)

  plt.subplot(1,3,1)
  plt.scatter(x,y,c=time,s=10)
  plt.colorbar(label="Time (yr)")
  plt.title('Orbit')
  plt.axis('equal')
  plt.xlabel('X (AU)')
  plt.ylabel('Y (AU)')

  plt.subplot(1, 3, 2)
  plt.plot(time, x, label='X')
  plt.plot(time, y, label='Y')
  plt.plot(time, np.sqrt(x**2+y**2), label='Radius')
  plt.title('Position vs. Radius')
  plt.xlabel('Time (yr)')
  plt.ylabel('Distance (AU)')
  plt.legend()

  plt.subplot(1, 3, 3)
  plt.plot(time, vx, label='Vx')
  plt.plot(time, vy, label='Vy')
  plt.plot(time, np.sqrt(vx**2 + vy**2), label='Total Velocity')
  plt.title('Velocity vs. Time')
  plt.xlabel('Time (yr)')
  plt.ylabel('Velocity (AU/yr)')
  plt.legend()
```
* The main function is going to modify the parameters of the model more easily; it is going to take in the initial x position (𝑥0), initial y position (y0), initial x velocity (v0x), initial y velocity (v0y), total time (tmax), time step (dt), and the default value of True for cromer. 
* The function will call our initialize, calculate, and make_plots functions, and return the arrays in this order: time, x-position, y-position, vx, and vy. 
```python
def main (x0,y0,v0x,v0y,tmax,dt,cromer=True):
  time,x,y,vx,vy = initialize(x0,y0,v0x,v0y,tmax,dt)
  time,x,y,vx,vy = calculate(time,x,y,vx,vy,dt,cromer=cromer)
  make_plots(time,x,y,vx,vy)

  return time,x,y,vx,vy
```
## Running The Program
* In this section of the lab, we defined our initial values of x0,y0,v0x, and v0y. We also defined the values of tmax and dt. Finally we called our main function. 
```python 
#Parameters
x0 = 1.0  # initial x position in AU
y0 = 0.0 # initial y position in AU
v0x = 0.0 # initial x velocity in AU/yr
v0y = 2 * np.pi  # initial y velocity in AU/yr
tmax = 1.0 # time in years
dt = 0.01 # time step in years
cromer=True
# Calling main
time,x,y,vx,vy = main(x0,y0,v0x,v0y,tmax,dt,cromer)
```
This created the plots:
![image](https://github.com/soph1125/Computational-Physics/assets/135039506/e4a29148-0c34-4029-a00b-b5f069f5c039)
* Earth's orbit is circular based on our graphs, and the radius of the Earth's orbit is determined by the distance between the Earth and the Sun. As our program runs, the distance between the Earth and the Sun varies. The radius is directly related to the distance between the Earth and the Sun, and the magnitude of the velocity tells us information about the speed of the Earth which is represented by vx and vy. 

## Modifying The Initial Velocity
* If the Earth's velocity suddenly increased then its orbit would change shape. This is because an increase in the Earth's velocity would cause the orbit to change its shape. In particular, the orbit would become more elliptical. This is due to Kepler's Law, because as the velocity of Earth changes, the balance between gravitational attraction and the planet's inertia is now altered, creating a more elliptical orbit. 
```python
#Increasing the initial velocity by 1
x0 = 1.0 # initial x position in AU
y0 = 0.0 # initial y position in AU
v0x = 0.0  # initial x velocity in AU/yr
v0y = 2 * np.pi + 1 # initial y velocity in AU/yr
tmax = 1.9 # time in years
dt = 0.01 # time step in years
cromer=True

# Calling main
time,x,y,vx,vy = main(x0,y0,v0x,v0y,tmax,dt,cromer)
```
![image](https://github.com/soph1125/Computational-Physics/assets/135039506/42e03599-c56a-48d5-b1aa-78480b4dcda6)
* This was repeated, but now the initial velocity is being decreased by 1
```python
x0 = 1.0 # initial x position in AU
y0 = 0.0 # initial y position in AU
v0x = 0.0  # initial x velocity in AU/yr
v0y = 2 * np.pi - 1 # initial y velocity in AU/yr
tmax = 0.70 # time in years
dt = 0.01 # time step in years
cromer=True

# Calling main
time,x,y,vx,vy = main(x0,y0,v0x,v0y,tmax,dt,cromer)
```
![image](https://github.com/soph1125/Computational-Physics/assets/135039506/cb7e3491-2cb3-414e-94cf-a21bf7fc0339)

* When the initial velocity is increased, the Earth's orbit becomes more elliptical, and the distance between the Earth and the Sun varies as the planet moves through its elliptical path. The Earth's speed increases as it approaches the Sun and decreases as it moves away.

* When the initial velocity is decreased, the Earth's orbit becomes less elliptical, and the distance between the Earth and the Sun changes. The Earth's speed decreases as it approaches the Sun and increases as it moves away. 

* Kepler's 1st Law is consistent with our lab because the Earth's orbit presents elliptical characteristics. The eccentricity of the orbit determines whether a planet orbits in a more circular or more elliptical path. For a circular orbit, the eccentricity is 0, while an eccentricity greater than 0 signifies an elliptical orbit.

* Kepler's 2nd Law is also consistent with our lab because the Earth travels faster when closer to the Sun. Our results do align with Kepler's 2nd Law, which describes the relationship between a planet's orbital speed and its distance from the Sun, as Earth's orbit was just represented graphically, and the variable that changes was velocity. 

## Stability Of The Orbital Model
* In this section of the lab, we re-ran our program but increased the total time to 2,3, and 4 years. Below tmax is set to 2 years. 
```python
x0 = 1.0 # initial x position in AU
y0 = 0.0 # initial y position in AU
v0x = 0.0 # initial x velocity in AU/yr
v0y = 2 * np.pi # initial y velocity in AU/yr
tmax = 2 # time in years
dt = 0.01# time step in years
cromer=True

# Calling main
time,x,y,vx,vy = main(x0,y0,v0x,v0y,tmax,dt,cromer)
```
![image](https://github.com/soph1125/Computational-Physics/assets/135039506/ad59a94b-2038-483b-909c-eef1619be7f6)
* The orbit does not stay stable over extended periods. If the orbits were stable, then the points from multiple orbits would overlap. 

## Euler vs. Euler-Cromer Method
* We reran the initial model, but used the Euler method instead of the Euler-Cromer method. 
* Tmax was set to 4 years to see if and how the orbit was going to change with time. 
```python
x0 = 1.0  # initial x position in AU
y0 = 0.0 # initial y position in AU
v0x = 0.0 # initial x velocity in AU/yr
v0y = 2 * np.pi  # initial y velocity in AU/yr
tmax = 4.0 # time in years
dt = 0.01 # time step in years

cromer=False

# Calling main
time,x,y,vx,vy = main(x0,y0,v0x,v0y,tmax,dt,cromer=cromer)
```
![image](https://github.com/soph1125/Computational-Physics/assets/135039506/a6923967-337c-44a4-b9ec-cfd8d686a1cf)

* The orbit does not stay entirely stable when using the Euler method. 
* Over time, the radius and speed fluctuate, this implies that there is no conservation of total energy in the Earth-Sun model.
* Yes, my results are consistent with observations from using the Euler method in simple harmonic motion, showing potential energy drift.
* The Euler method is not ideal for modeling planetary motion as it lacks the necessary accuracy and stability. 

## Adapting My Model
* In this section I used my code to model the motion of another planet; my planet was Mars.
```python
x0_mars = 1.00
v0x_mars = 0.0
v0y_mars = 2 * np.pi *1.52 / 1.88
tmax_mars = 0.650
dt_mars = 0.01
cromer=True
time_mars, x_mars, y_mars, vx_mars, vy_mars = main(x0_mars, y0, v0x_mars, v0y_mars, tmax_mars, dt_mars, cromer)
```
![image](https://github.com/soph1125/Computational-Physics/assets/135039506/eb7fc5a6-c12a-4df0-bca5-b3a7ee53e627)




