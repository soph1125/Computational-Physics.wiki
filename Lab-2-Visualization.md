# Goal
The goal of this lab was to introduce basic plotting techniques and other visualization functions that we will be using throughout the remainder of the semester. 

# Overview
In this lab, we had a few function reviews, we learned how to read data from a file and then extract certain data sets from it, created two different polar plots, learned how to display an image, and created a histogram of randomized data. 

## Function using the Modulo Operator 
The modulo operator (%) returns the remainder of a division. This code should print out 0 and 1.
```python
result1 = 10%2
print(result1)

result2 = 9%2
print(result2)
```

## Reading In Data
In order to read in data from a file we must use !wget in front of the website, or file name.
To see the contents of our file we use:
``` python 
!ls
""" Now if we want to plot the temperature and magnitude of the stars we have to create two columns of data """
star_data = np.loadtxt('stars.txt')
temp = star_data[:,0]
mag = star_data[:,1]
""" For our plot: """
plt.figure(figsize=(7,6))
plt.plot(temp, mag, 'b*', alpha=0.2)
plt.xlim(0, 13000)
plt.ylim(-5,20)
ax = plt.gca()
ax.invert_xaxis()
ax.invert_yaxis()
plt.xlabel('Temperature')
plt.ylabel('Magnitude')
plt.text(11000,15,'White Dwarfs', fontsize=10, color='blue')
plt.text(5000,0,'Giants', fontsize=10, color= 'black')
```

## A Line Plot on a Polar Axis
```python 
# create an array of radial values, r, that range from 0 to 2 with 200 steps
import matplotlib.pyplot as plt
import numpy as np
# create an array of angles, theta, that is 2*np.pi*r
r = np.arange(0,2, 0.01)
theta= 2*np.pi*r
# the main plotting commands are in place below
fig, ax = plt.subplots(subplot_kw={'projection': 'polar'})
ax.plot(theta, r)
ax.set_rmax(2)
ax.set_rticks([0.5, 1, 1.5, 2])  # Less radial ticks
ax.set_rlabel_position(-22.5)  # Move radial labels away from plotted line
ax.grid(True)
ax.set_title("A line plot on a polar axis", va='bottom')
plt.show()
```

## Displaying an Image 
To display an image we still have to use the '!wget' command. It is easier if the image is a pdf, or jpeg file. The code below displays a picture of my dog.
```python 
from google.colab import files
uploaded = files.upload()
myimage = image.imread("IMG_4803.jpeg")
plt.imshow(myimage)
```

## Fitting A Straight Line To Data
In this example, we read in the data file from Rober Millikan that measured the photoelectric effect. In this example we created a plot, and determined the values of the work function and Planck's constant from the slope and intercept of our graph. 
```python
!wget "https://websites.umich.edu/~mejn/cp/data/millikan.txt"
millikan_data = np.loadtxt('millikan.txt')
#Here I just read into the data

plt.figure(figsize=(6, 6))
frequency = millikan_data[:,0]
voltage = millikan_data[:,1]
c = np.polyfit(frequency,voltage,1)
xline = np.linspace(min(frequency),max(frequency),100)
yline = np.polyval(c,xline)
plt.scatter(frequency,voltage, label = 'Data')
plt.plot(xline,yline, color='pink', label = 'Best-Fit Line')
plt.xlabel('Frequency (Hz)')
plt.ylabel('Voltage (V)')
plt.legend()
plt.show()
e = 1.6*10**-19   # Charge of the electron in Coulombs
h = c[0] * e   # Planck's constant
work_function = c[1] * e
print("Work Function :", work_function, "Joules")
print("Planck's Constant(h):", h, "Joule/second")
```

## Histograms 
In this problem, we generated 100 random values that are drawn from a Gaussian distribution, and we plotted the values in a histogram. From here, we will calculate the average and standard deviation, and show these values on the histogram.
```python
# explore the function using help
help(np.random.normal)

#This is my histogram
plt.figure(figsize=(8,6))
gauss_values = np.random.normal(size=100)
plt.hist(gauss_values, bins=20, alpha=0.6, color='blue' )

# add code to plot a vertical line at the average
plt.axvline(np.mean(gauss_values), color='pink', linestyle='dashed')

# add code to plot dotted vertical lines at
plt.axvline(np.mean(gauss_values) + np.std(gauss_values), color='pink', linestyle='dotted', linewidth=2, label='Mean + std')
plt.axvline(np.mean(gauss_values) - np.std(gauss_values), color='pink', linestyle='dotted', linewidth=2, label='Mean - std')
# average + std
# average - std
plt.xlabel('Random Values')
plt.ylabel('Frequency')
plt.title('Histogram of Random Values')
plt.legend()
plt.show()

``` 
