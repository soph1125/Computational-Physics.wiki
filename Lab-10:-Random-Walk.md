# Overview and Goals:
* In this lab, our main focus was exploring the concept of a random walk in various dimensions. By simulating a random walk with random walkers and observing the behavior over some time, we can investigate the relationship between step size, and the properties that make up a random walk. 

## Part 0:
* In this section we are using np.random.random to generate a random number between 0 and 1. We wanted to create a function that was going to return a random number between 1 and 7, and then we are going to create three plots, each with different amounts of rolls. 

The function:
``` python 
def rolldie():
  return np.random.randint(1,7)

rolls_10 = []
rolls_100 = []
rolls_1000 = []

for i in range(10):
  rolls_10.append(rolldie())

for i in range(100):
  rolls_100.append(rolldie())

for i in range(1000):
   rolls_1000.append(rolldie())
```
* This code is going to generate a random number between 1 and 6, and then we are going to have three cases, the first case has 10 rolls, the second has 100, and the third has 1000. 
* The following code creates the plot:
``` python 
plt.figure(figsize=(12,6))

plt.subplot(1,3,1)
plt.hist(rolls_10, bins = np.arange(0,8), color = 'blue')
plt.title('10 Rolls')
plt.xlabel('Roll')
plt.ylabel('Frequency')


plt.subplot(1,3,2)
plt.hist(rolls_100, bins = np.arange(0,8), color = 'magenta')
plt.title('100 Rolls')
plt.xlabel('Roll')
plt.ylabel('Frequency')


plt.subplot(1,3,3)
plt.hist(rolls_1000, bins = np.arange(0,8), color = 'purple')
plt.title('1000 Rolls')
plt.xlabel('Roll')
plt.ylabel('Frequency')

plt.tight_layout()
plt.show()
```
![image](https://github.com/soph1125/Computational-Physics/assets/135039506/bc8b35f3-73bb-4155-ad9f-78f1bc029771)

* As we can see from the three histograms, as the number of rolls increases, the distribution becomes more evenly spread out. 

## Part 1: Random Walkers in One Dimension
* In this section we wanted to generate a 1 dimenstional random walker that has an equal probability of taking a step of length 1, to the left, or to the right. 
* To generate which direction the walker takes, we generate a random number: if the number is less than 0.5, the walker takes a step to the left. If the number is greater than 0.5, the walker take a step to the right. 
* By creating a function that calculates the position after a number of steps (Nstpes), we can see what path they took. The function will return the position of the walker. 
``` python 
def randomwalker(Nsteps = 100 , stepsize = 1):
  x = np.zeros(Nsteps)
  for i in range (1, Nsteps):
    if np.random.random() < 0.5 :
      x[i] = x[i - 1] - stepsize
    else:
      x[i] = x[i - 1] + stepsize
  return x
``` 
* But now, we want to compare the positions of two random walkers. To do so:
``` python 
# your code and graph here
walker1 = randomwalker()
walker2 = randomwalker()

plt.plot(walker1, marker='o', color = 'magenta', label='Walker 1')
plt.plot(walker2, marker='s', color = 'purple', label='Walker 2')
plt.xlabel( 'Number of Steps')
plt.ylabel('Position')
plt.legend()
plt.title('Positions of Two Random Walkers')
plt.show()
```
* This generates a plot that shows how a walkers position relates to time, and that each step is randomized based on the number generated. 
![image](https://github.com/soph1125/Computational-Physics/assets/135039506/5e34c889-75bb-41f5-adb5-507df1a67725)

* Following this, we wanted to calculate and then plot the mean square distance as a function of step number. 
* We fit the mean square distance for a sample of 500 walkers, and each walker will take 100 steps. 
* To do so, we use the code:
``` python 
Nwalkers = 500
Nsteps = 100
# create an array xsq_sum to store 100 values of the x^2
xsq_sum = np.zeros(Nsteps)
# create a loop to call your function 500 times (or Nwalkers times)
for i in range(Nwalkers):
  x = randomwalker(Nsteps)
  xsq_sum += x ** 2
# after each call, square the x values that are returned and add them to xsum

# once the loop is over, divide xsum by the number of walkers to get xsq_ave
xsq_ave = xsq_sum / Nwalkers
``` 
* To create the plot of our data, we use the code:
``` python 
# create a plot of xsq_ave versus the number of steps.
plt.plot(xsq_ave, label = 'Data')
plt.xlabel('Number of Steps')
plt.ylabel('Mean Square Distance')
plt.title('Mean Square Distance vs. Number of Steps')

# fit a polynomial to your data
best_fit_line = np.polyfit(np.arange(len(xsq_ave)), xsq_ave , 1)


# plot the best-fit polynomial with the data
x_data = np.arange(len(xsq_ave))
y_data = np.polyval(best_fit_line,x_data)
plt.plot(x_data,y_data, color = 'magenta', label = 'Best Fit Line')
plt.legend()
plt.show()
```
![image](https://github.com/soph1125/Computational-Physics/assets/135039506/b99e79ad-f072-4594-8617-2903235a03b0)

* The plot had a best-fit line of y = 0.971x+0.069, the best-fit line is linear, but we can notice that the data points do not fall in a perfectly straight line because we have the randomized steps. 

* To figure out the relationship between the step size, and best-fit slope, we repeated the mean square distance calculations but for step sizes of 2,3, and 4. 
* As the step size increases by one, the slope doubles, and the root-square-mean distance scales with the square root of time; this can be modeled with a relationship t^1/2, where t=time. 
* The code to compute the slope is:
``` python
# Your code here
step_sizes = [ 2, 3, 4]
slopes = []

for size in step_sizes:
  xsq_sum = np.zeros(Nsteps)
  for i in range(Nwalkers):
    x = randomwalker(Nsteps, stepsize=size)
    xsq_sum += x**2

  xsq_ave = xsq_sum / Nwalkers
  line_best_fit = np.polyfit(range(Nsteps), xsq_ave, 1)
  slope = line_best_fit[0]
  slopes.append(slope)

print(f' When the step size is {step_sizes[0]} the slope is {slopes[0]}')
print(f' When the step size is {step_sizes[1]} the slope is {slopes[1]}')
print(f' When the step size is {step_sizes[2]} the slope is {slopes[2]}')
```

## Part 2: Random Walk-in 2D 
* In this section, we wanted to simulate a random walk in 2D, that allows the walker to make a step of 1 unit, in a random direction. We use the code:
``` python 
# write a function randomwalker2d here
def randomwalker2d(Nsteps=100,stepsize=1):
  x = np.zeros(Nsteps)
  y = np.zeros(Nsteps)

  for i in range(1,Nsteps):
    direction = np.random.random()*2*np.pi
    xnew = x[i-1] + stepsize*np.cos(direction)
    ynew = y[i-1] + stepsize*np.sin(direction)

    x[i] = xnew
    y[i] = ynew
  return x,y

# create a test for your randomwalker2d function and plot the resulting (x,y) positions

x, y = randomwalker2d()

plt.plot(x, y)
plt.xlabel('X Position')
plt.ylabel('Y Position')
plt.title('2D Random Walk')
plt.show()
```
* This generates the plot: 
![image](https://github.com/soph1125/Computational-Physics/assets/135039506/53828f0d-0fb3-4160-b0e8-451628c6155d)
* This plot shows the x position and y position of the random walk in two dimensions. 
* Motion is diffusive, the step size of the walker is proportional to t (time). 

* In order to determine how <r^2> scales with the number of steps, we needed:
``` python
# determine how <r^2> scales with the number of steps, as we did in Part 1
Nsteps = 100
Nwalkers = 500


rsq_sum = np.zeros(Nsteps)

for i in range(Nwalkers):
  x,y = randomwalker2d(Nsteps)
  rsq_sum += x**2 + y** 2

rsq_ave = rsq_sum / Nwalkers

# the plot that corresponds and shows R-squared vs. Steps:
plt.figure()
plt.plot(rsq_ave)
plt.xlabel('Time Steps')
plt.ylabel('R-squared Average')
plt.title('R-squared vs. Steps')
#plt.show()

bestfit= np.polyfit(np.arange(len(rsq_ave)), rsq_ave , 1)
xline= np.arange(len(rsq_ave))
yline = np.polyval(bestfit, xline)

plt.plot(xline,yline)
```
![image](https://github.com/soph1125/Computational-Physics/assets/135039506/459df442-e75e-44e6-9296-6e57384b06f6)
* Just as the mean-square-distance graph; the best-fit line is linear, while the steps is close to straight, but not quite, but this is from the randomization factor. 

## Part 3: Brownian Motion 
* In this part of the lab, we wanted to simulate the motion of a gas particle as it undergoes collisions with other gas molecules.
* Using code from part 2 and adding code that confines the particle to length L=10, we are able to visualize the motion of the particle for 100 steps. 
* To do so:
``` python 
# Your code here
def brownian_motion(Nsteps=100,stepsize=1,L=10):
  x = np.zeros(Nsteps)
  y = np.zeros(Nsteps)

  for i in range(1, Nsteps):
    direction =  np.random.random()*2*np.pi
    xnew = x[i-1] + stepsize*np.cos(direction)
    ynew = y[i-1] + stepsize*np.sin(direction)
    while (xnew<-L/2)  | (xnew>L/2):
      direction =  np.random.random()*2*np.pi
      xnew = x[i-1] + stepsize*np.cos(direction)
      ynew = y[i-1] + stepsize*np.sin(direction)

    x[i] = xnew
    y[i] = ynew

  return x, y

# plot the (x,y) position of the particle using 100 steps

plt.figure()
plt.plot(x,y, color = 'magenta')
plt.xlabel('X - Position')
plt.ylabel('Y - Position')
plt.title('Brownian Motion with 100 Steps')
plt.xlim(-5,5)
``` 
![image](https://github.com/soph1125/Computational-Physics/assets/135039506/10eca097-5db7-42f1-b712-f783eb074511)

* Now that this is modeled with 100 steps, we can see the Brownian Motion of the gas particle. 
* Following this, we plotted the x and y positions of the particle using 1000 steps. 
![image](https://github.com/soph1125/Computational-Physics/assets/135039506/039476d9-5754-4a82-9e59-68e8b0eb41e3)

## Part 4: Animating the Brownian Motion
* In this section, the goal was to animate the Brownian Motion; the code to do so:
``` python 
# ANIMATION CODE
# number of steps of random walker
nsteps = 10
print(f"Our animation will have {nsteps} timesteps")
L = 10 # length of the box that the particle is in


# call your random walker function to get the
# x and y positions
# pass in the length of the box L and the number of steps nsteps
xrand, yrand = brownian_motion(nsteps, stepsize=1, L=10)

fig = plt.figure()
# set the range of our axes to the size of the box
ax = plt.axes(xlim=(-L/2, L/2), ylim=(-L/2,L/2))


# We also need to create an empty point that we'll draw into each frame
# This looks weird but it's just a regular plot...with no data in it!
point, = ax.plot([], [], 'ro', markersize=20)

# We need an initialization function that empties the point at the start
# of the animation
#
# These initialization routines are fairly common in other programs and
# routines.
#
# Note that all this is doing is emptying out the data!
def init():
    point.set_data([], [])
    return point,

# Now we need an animate function that takes in the step number
# and sets the values for the points
def animate(i):
    xpos = xrand[i]
    ypos = yrand[i]
    point.set_data(xpos, ypos)
    return point,

# Note that the number of frames is the number of steps here, though it doesn't have to be
# interval is the time in milliseconds between frames
# blit is whether or not to *only* draw the new stuff, see what happens when it's False
anim_walker = FuncAnimation(fig, animate, init_func=init,
                               frames=nsteps, interval=100, blit=True)

# We need this so it doesn't draw an extra figure
plt.close()
# This animation will have 10 timesteps. 
``` 
* To run the animation:
``` python 
# Run the animation here
rc('animation', html='jshtml')
anim_walker
``` 
This animation shows the motion of the gas particle, as it starts in the middle of the box. 
