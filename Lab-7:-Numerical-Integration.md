# Overview
* In this lab, we wrote code to implement the trapezoid method of integration. We used the function we created to calculate several different physical situations, and then we compared our function with python's built-in numerical integrators. 

## Part 1: Write a Function to Implement the Trapezoid Integration Method
* This function was going to take in an array of y values, an array of x values, spanning from xmin to xmax, and it is going to integrate using the trapezoid method. 
``` python 
def trap(x_vals,y_vals):
  area = 0
  for i in range(1,len(x_vals)):

    trap_area = 0.5 * ((y_vals[i] + y_vals[i-1]) * (x_vals[i] - x_vals[i-1]))
    area += trap_area

  return area
```
This function returns the integral of f(x) between xmin and xmax. 

## Part 2: Calculate the Area Under the Half Circle
* The general equation for a circle is 𝑟2=𝑥2+𝑦2, and for a circle of r=2, we can solve for the y coordinate and get: 𝑓(𝑥)=y= sqrt(2^2-x^2).
In this section we wrote a function that returns the y values fo the circle, and we set the default radius to equal 2. 
``` python
def mycircle(x, radius=2):

  y_values = np.sqrt(radius**2 - x**2)

  return y_values
```
* To calculate the area under the half circle using integration, we set up an array of x values with -2 <= x <= 2, with 100 divisions between -2 and 2.  
``` python
x_values = np.linspace(-2, 2, 100)
y_values = mycircle(x_values)
```
To determine the accuracy of the integral, we compared the answer we received with the accepted value of the integral, and then calculated the percent error.
```python
area = trap(x_values, y_values)
print(f"Area under the half circle: {area:.5f}")
```

* We repeated the above calculations but divided the region into 1000 steps: 
``` python
x_values = np.linspace(-2, 2, 1000)
y_values = mycircle(x_values)

area = trap(x_values, y_values)
print(f"Area under the half circle: {area:.5f}")

known_area = np.pi * 2 ** 2 /2 
percent_error = np.abs(known_area - area) / known_area * 100
print(f"Percent error: {percent_error: .2f}%")
```
* The accuracy of our integral gets more accurate as we increase the step size, with 1000 steps we have 0.0% error, rather than the 0.11% error we reciveved with 100 steps. 

## Part 3: Integral of the Gaussian Distribution
* In this section we used the gaussian function/normal distribution that takes in x, mean, and sigma, calculates f(x), and then returns f(x). 
To do so: 
``` python 
def mygauss(x, mean, sigma):
    exponent = -0.5 * ((x - mean) / sigma)**2

    gauss_function = (1 / (np.sqrt(2 * np.pi) * sigma)) * np.exp(exponent)

    return gauss_function
``` 
From here we chose to integrate the gaussian between -sigma and sigma, compare our results with the expected answer, and calculate the percent error. 
```python
mean_value = 0
sigma_value = 1

x_values_gaussian_1sigma = np.linspace(-sigma_value, sigma_value, 100)
y_values_gaussian_1sigma = mygauss(x_values_gaussian_1sigma, mean_value, sigma_value)

area_1sigma = trap(x_values_gaussian_1sigma, y_values_gaussian_1sigma)

print(f"Area under the Gaussian between -1sigma and 1sigma: {area_1sigma:.5f}")

known1=0.682
percent_error1 = np.absolute(known1 - area_1sigma) / (known1) * 100
print(f"Percent error from -1sigma to 1sigma is : {percent_error1:.2f}")
```
Then we calculated the integral from -2sigma to 2sigma:
```python
mean_value = 0
sigma_value = 1

x_values_gaussian_2sigma = np.linspace(-2*sigma_value, 2*sigma_value, 100)
y_values_gaussian_2sigma = mygauss(x_values_gaussian_2sigma, mean_value, sigma_value)

area_2sigma = trap(x_values_gaussian_2sigma, y_values_gaussian_2sigma)

print(f"Area under the Gaussian between -2sigma and 2sigma: {area_2sigma:.5f}")

known2=0.272+0.682
percent_error2 = np.absolute(known2 - area_2sigma) / (known2) * 100
print(f"Percent error from -2sigma to 2sigma is : {percent_error2:.2f}")
```
Our last integration in this section was from -3sigma to 3sigma:
```python
mean_value = 0
sigma_value = 1

x_values_gaussian_3sigma = np.linspace(-3*sigma_value, 3*sigma_value, 100)
y_values_gaussian_3sigma = mygauss(x_values_gaussian_3sigma, mean_value, sigma_value)

area_3sigma = trap(x_values_gaussian_3sigma, y_values_gaussian_3sigma)

print(f"Area under the Gaussian between -3sigma and 3sigma: {area_3sigma:.5f}")

known3=0.272+0.682+0.042
percent_error3 = np.absolute(known3 - area_3sigma) / (known3) * 100
print(f"Percent error from -3sigma to 3sigma is : {percent_error3:.2f}")
```
## Part 4: Using Python Built-In Functions 
* IN this section we revisited part 1 and then used Python's built-in functions to complete the integration. 
* To perform this integration, we used the scipy.integrate.trapezoid function. 
```python
# import scipy.integrate.trapezoid
from scipy.integrate import trapezoid
# set up x and y arrays for the half circle
x_values_halfcirc = np.linspace(-2,2,100)
y_values_halfcirc = mycircle(x_values_halfcirc)
# call scipy.integrate.trapezoid to perform the integration
area_halfcirc = trapezoid(y_values_halfcirc, x_values_halfcirc)
# print your result and the expected answer in a formatted print statement
print(f"Used scipy.integrate.trapezoid for the half circle:")
print(f"area = {area_halfcirc:.5f}")
print(f"Expected answer for the half circle: {area:.5f}")

# import scipy.integrate.trapezoid
from scipy.integrate import trapezoid
# set up x and y arrays for the gaussian
x_values_gauss = np.linspace(-sigma_value, sigma_value, 100)
y_values_gauss = mygauss(x_values_gauss, mean_value, sigma_value)
# call scipy.integrate.trapezoid to perform the integration between $-1\sigma \le x \le 1\sigma$.
area = trapezoid(y_values_gauss, x_values_gauss)
# print your result and the expected answer in a formatted print statement
print(f"Used scipy.integrate.trapezoid for the integration between -sigma and sigma:")
print(f"area = {area:.5f}")
print(f"Expected answer for the gauss is : {area_1sigma:.5f}")
```
## Part 5: Calculating Area Using Monte Carlo
* In this section we wrote the function mcintegrate that will calculate the area of a half circle using the Monte Carlo method. 
* Our function has an optional input argument, visualize, with a default value of false, but when visualize=true, the function creates a plot that shows: the function being integrated with a solid black line, the points that fall below the function as blue circles, the points that fall above the function as red circles, a title that displays the area. 
The following code snippets demonstrate how we used the Monte Carlo method and the visualization it provides. 

``` python
def mcintegrate(function, x_range, y_range, visualize=False):
  number_of_points = 10000
  x_random = np.random.uniform(low=-2, high=2, size=number_of_points)
  y_random = np.random.uniform(low=0, high=2, size=number_of_points)

  func_values = function(x_random)

  if visualize:
    plt.plot(x_random, y_random, 'o', color='red', markersize=3, label='Random Points')
    plt.plot(x_random[func_values >= y_random], y_random[func_values >= y_random], 'o', color='blue', markersize=3,label='Points Below Curve')
    x_curve = np.linspace(x_range[0], x_range[1], 1000)
    plt.plot(x_curve, function(x_curve), color='black', linewidth=3, label='Function')
    plt.title(f'Monte Carlo Integration and Its Estimated Area: {area:.5f}')
    plt.xlabel('x')
    plt.ylabel('y')
    plt.legend()
    plt.show()


  return area

# your code to calculate the area of a half circle using monte carlo
x_range_values_halfcirc = [-2,2]
y_range_values_halfcirc = [0,2]
area_mc = mcintegrate(mycircle, x_range_values_halfcirc, y_range_values_halfcirc,  visualize=True)
print(f"The Monte Carlo estimates the area for the half circle to be: {area_mc:.5f}")
```
![image](https://github.com/soph1125/Computational-Physics/assets/135039506/ac17937a-8655-406c-9690-0030eff63079)

