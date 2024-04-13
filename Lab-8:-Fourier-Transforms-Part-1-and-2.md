# Part 1 
## Overview 
* In this lab, the primary focus was to develop an understanding of Fourier Transforms; a tool used in signal processing. Fourier transforms allow us to break down complex signals into sine and cosine waves, these can reveal frequencies otherwise not seen. 
## Goals 
* Apply Fourier Transforms to real-world data. 
* Sum up sign waves to highlight the concept of the Fourier series. 
* Explore the qualities of different musical instruments through their frequency. 

## Part 1: Summing Cosine Functions
* In part 1, we needed to create a graph of 3 different cosine functions; the general form of the cosine function is y(t) = Acos(𝜔𝑡+𝜙).
* The code below shows all three curves with different amplitude, angular frequencies, phase shifts, and the sum of all three cosine functions. 

``` python
# use linspace to set up time array called t
t = np.linspace(0,4,100)
# set up the three cosine curves
omega = np.array([np.pi, 2*np.pi, 4*np.pi])
Amplitude = np.array([0.5,1,0.75])
phase_shifts = np.array([np.pi/2 , np.pi , 3*np.pi / 2])

cosine_curves = [Amplitude[i] * np.cos(omega[i] * t + phase_shifts[i]) for i in range(3)]
sum_wave = np.sum(cosine_curves, axis=0)

plt.plot(t, cosine_curves[0], label='Cosine 1', color = 'black')
plt.plot(t, cosine_curves[1], label='Cosine 2', color = 'magenta')
plt.plot(t, cosine_curves[2], label='Cosine 3', color = 'orange')
plt.plot(t, sum_wave, label='Sum of Cosines', color = 'green')
plt.xlabel('Time (seconds)')
plt.ylabel('Amplitude')
plt.grid()
plt.legend()
plt.show()
```

* This code creates the plot:
![image](https://github.com/soph1125/Computational-Physics/assets/135039506/15b5b7f4-4682-4a41-9b18-6cbdcbe27593)
* This graph is significant because these are our cosine waves before undergoing the Fourier Transform. 

## Part 2: Compute the Fourier Transform of Your Summed Wave
* In this section, we used the FFT function from numpy in order to compute the Fourier transform of the sum of all three cosine waves that were just graphed. 
* To do so, we used code: 

``` python 
from numpy.fft import fft
# get the FFT of the summed wave
# save the output into the variable Y

Y = fft(sum_wave)
#######################################################
## the following code will help convert the output from
## fft into a result we can interpret
#######################################################

n=len(t)

power = np.abs(Y[1:int(n/2)])/(n/2+1)# the power

# the following code converts the time array to a frequency array
TMAX = (t[1]-t[0]) * (n-1)
df = 1/TMAX # this is the lowest frequency we can sample
frequency=np.arange(int(n/2)) * df


# create a figure showing power versus frequency
plt.grid()
plt.plot(frequency[0:-1], power, color = 'magenta', label = 'Fourier Transformation')
plt.xlabel('Frequency')
plt.ylabel('Power')
plt.legend()
plt.show()
``` 
* This creates the graph: 
![image](https://github.com/soph1125/Computational-Physics/assets/135039506/8cd27dca-5ef8-48d2-b30b-6c094b17d4fe)

**Questions**
1. Which frequencies have a significant amplitude (coefficient > 0.10)?
* Significant amplitudes are observed at the frequencies that correspond to the angular frequencies of the three cosine waves that were graphed in part 1. Their angular frequencies are pi, 2pi, 4pi radians per second. 

2. How do these frequencies relate to the frequencies of the three waves that you used to create ```sumwave```?
* The significant frequencies in the Fourier transform of "sumwave" relate to the individual cosine waves that were previously graphed. Each peak in the spectrum represents the sum of the frequencies from the individual waves, and from this, it creates a new signal.

3.  How does the amplitude of the Fourier coefficients relate to the amplitude of the three cosine waves that were summed to create ```sumwave```?
* The frequencies with higher amplitudes contribute more significantly to the overall amplitude of the "sumwave" function. 

## Part 3: Analyzing the Periodicity in Sunspots
* By using the data file sunspots.txt, we can create a plot of the # of sunspots versus month, and we can estimate the period of the sunspot cycle. 

* Here we are reading in the file, and saving the month as month, and the number of sunspots as nspots. This is so it is easier to graph the data from the file. 

``` python
!wget http://www-personal.umich.edu/~mejn/cp/data/sunspots.txt
data = np.loadtxt("sunspots.txt", dtype = float)
month = data[:,0]
nspots = data[:,1]
```

* Here is the code to create the graph:
``` python 
plt.plot(month, nspots, color = 'magenta')
plt.xlabel('Month')
plt.ylabel('Number of Sunspots')
plt.grid()
plt.show()
``` 
![image](https://github.com/soph1125/Computational-Physics/assets/135039506/e4263f47-97b1-440f-9476-7fd49b40c716)

* This graph shows the months vs. number of sunspots 
* From here we need to analyze the number of sunspots but now we are going to use the Fourier Transform. 
* The following code is going to create a graph that uses fft function to compare the period of the signal, to the power of the signal. 
