# Goal
The goal of this lab was to introduce basic plotting techniques and other visualization functions that we will be using throughout the remainder of the semester. 

# Overview
In this lab, we had a few function reviews, we learned how to read data from a file and then extract certain data sets from it, created two different polar plots, learned how to display an image,  

## Function using the Modulo Operator 
"""" This formatted printing statement prints my list, and then my list to two decimal places """
```python
myration=10/3
print(myratio)
print(f"my ratio = {myratio:.2f}")
```
## Lists
""" This list is a set of numbers, and the following code tells me a specific entry, and how many entries there are in the list """
```python
fib = [1,2,3,5,8,13,21,34,55,84]
print("Second entry in the list:", fib[1])
print("Eighth entry in the list:", fib[7])
number_entries=len(fib)
print(f"The number of entries in the list is", number_entries)
```
## Loops
```python
""" We mainly use for and while loops; these examples will print out even numbers in a specific range, print out even numbers in a specific range, and then add a certain multiple of a number that is less than 100. """
numbers=0
while numbers <= 10:
  print(numbers)
  numbers +=2

for numbers in range(0,11,2):
  print(numbers)

multiples_of_three=0
for numbers in range (0,100,3):
  multiples_of_three += numbers

print("The sum of the multiples of 3, that are less than 100 are:", multiples_of_three)
```
## Conditionals
```python 
""" This conditional is going to state which product is larger than the other """
product_1= 25 * 32
product_2= 17 * 49
if product_1 > product_2:
  print(f"Product one is bigger than product two")
elif product_1 < product_2:
  print(f"Product two is larger than product one")
else:
  print(f"The products are equal")

""" This next conditional is going to tell us if the two strings are equal, if they are not, then it will indicate where in the list, and why """
x = "00000000000000000000000000000000000000000000000000"
y = "00000000000000000000000000000000000000000000O00000"
if x == y:
  print(f"The strings are equal")
else:
  print(f"The strings are not equal")
  differences= [(i , x[i], y[i]) for i in range(len(x)) if x[i] != y[i]]
  print("Differences:")
  for diff in differences:
    print(f"At index {diff[0]}, x has '{diff[1]}' and y has '{diff[2]}'")
```

## Functions
```python
def addone(x):
     """ add one to the input number """
    return x+1 

"""This next function is going to convert feet to miles and display the conversions in an array """
def feet2miles (feet=100):
  miles =feet/5280
  return miles
m = feet2miles(5280)
print(m) 
m = feet2miles(1)
print(m)
m = feet2miles(1000)
print(m)
import numpy as np
myfeet = np.arange(1000,21000,1000)
mymiles=feet2miles(myfeet)
print("Array of values in feet:", myfeet)
print("Equivalent array in miles:", mymiles)
``` 

# Important Figures and Plotting
```python
""" This plot corresponds to a kinematics equation, the three graphs shown are: acceleration vs. time, velocity vs. time, and position vs. time """ 
import numpy as np
import matplotlib.pyplot as plt

y0 = 50
v0 = 15
g = 9.8

time_in_air = (2 * v0) / g
time_values = np.linspace(0, time_in_air, 1000)

height = y0 + v0 * time_values - 0.5 * g * time_values**2
velocity = v0 - g * time_values
acceleration = np.full_like(time_values, -g)

plt.figure(figsize=(10, 8))

plt.subplot(3, 1, 1)
plt.plot(time_values, acceleration)
plt.title('Acceleration vs. Time')
plt.xlabel('Time (seconds)')
plt.ylabel('Acceleration (m/s²)')

plt.subplot(3, 1, 2)
plt.plot(time_values, velocity)
plt.title('Velocity vs. Time')
plt.xlabel('Time (seconds)')
plt.ylabel('Velocity (m/s)')

plt.subplot(3, 1, 3)
plt.plot(time_values, height)
plt.title('Position vs. Time')
plt.xlabel('Time (s)')
plt.ylabel('Position (m)')

plt.tight_layout()

plt.show()
![Python Lab 01](https://github.com/soph1125/Computational-Physics/assets/135039506/ffa45e56-550b-4af6-9208-f27a9356d152)