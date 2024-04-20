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


